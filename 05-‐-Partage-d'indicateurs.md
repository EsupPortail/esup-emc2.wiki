# Partage d'indicateurs

Page recensant de indicateurs utilisés par des établissements pouvant être repris et quelques fonctions utilitaire pour faciliter le dépouillement.

## Fonctions utiliaires

Liste de fonction que l'utilisateur ayant accés à la base de données peut déclarer une fois et qui ensuite peut être utiliser pour les indicateurs

### Transcoding des caractères HTML

Les données qui proviennent d'éditeur en texte enrichi sont encodée avec des entités html ce qui transcode `déjà` en `d&eacute;j&agrave;`.
Ce qui rend illisible les exports CSV des indicateurs.

La fonction suivante permet de décoder les caractères les plus courants et peut être étendu au besoin pour des caractères oubliés.

```sql
CREATE OR REPLACE FUNCTION decode_html_entities(text)
    RETURNS text AS $$
DECLARE
    result text := $1;
BEGIN
    -- Entités françaises courantes
    result := REPLACE(result, '&eacute;', 'é');
    result := REPLACE(result, '&Eacute;', 'É');
    result := REPLACE(result, '&egrave;', 'è');
    result := REPLACE(result, '&Egrave;', 'È');
    result := REPLACE(result, '&ecirc;', 'ê');
    result := REPLACE(result, '&Ecirc;', 'Ê');
    result := REPLACE(result, '&agrave;', 'à');
    result := REPLACE(result, '&Agrave;', 'À');
    result := REPLACE(result, '&acirc;', 'â');
    result := REPLACE(result, '&Acirc;', 'Â');
    result := REPLACE(result, '&ugrave;', 'ù');
    result := REPLACE(result, '&Ugrave;', 'Ù');
    result := REPLACE(result, '&ucirc;', 'û');
    result := REPLACE(result, '&Ucirc;', 'Û');
    result := REPLACE(result, '&ocirc;', 'ô');
    result := REPLACE(result, '&Ocirc;', 'Ô');
    result := REPLACE(result, '&ccedil;', 'ç');
    result := REPLACE(result, '&Ccedil;', 'Ç');

    -- Entités courantes
    result := REPLACE(result, '&amp;', '&');
    result := REPLACE(result, '&lt;', '<');
    result := REPLACE(result, '&gt;', '>');
    result := REPLACE(result, '&quot;', '"');
    result := REPLACE(result, '&apos;', '''');
    result := REPLACE(result, '&nbsp;', ' ');

    RETURN result;
END;
$$ LANGUAGE plpgsql;
```

### Retrait des balises HTML

Les données qui proviennent d'éditeur en texte enrichi encode les mises en forme via des balises HTML ce qui est commode pour l'affichage dans l'application mais pollue les exportations CSV.

La fonction suivante permet retirer les balises.

```sql
CREATE OR REPLACE FUNCTION remove_html_tags(text)
    RETURNS text AS $$
DECLARE
    result text := $1;
BEGIN
    result := regexp_replace(result, '<[^>]+>', '', 'g');
RETURN result;
END;
$$ LANGUAGE plpgsql;
```

## Agent·es

### Agent·es sans affectation principale

Pour pouvoir calculer les chaînes hiérarchiques depuis les structures il est "nécessaire" que les agent·es aient une affectation principale.

```sql
select 
    max(a.c_individu) as c_individu, 
    max(a.prenom) as prenom, 
    max(a.nom_usage) as nom, 
    count(aca.id) as nb
from agent a
left join agent_carriere_affectation aca on a.c_individu = aca.agent_id and aca.t_principale = 'O'
where a.deleted_on IS NULL AND aca.deleted_on IS NULL
and   (aca.date_debut IS NULL OR aca.date_debut < now())
and   (aca.date_fin IS NULL OR aca.date_fin > now())
group by a.c_individu
having count(aca) = 0
```
## Chaînes hiérarchiques

### Lister les autorité·s et les agent·es associé·es en cours de validité.

Les autorités sont stockées dans la table `agent_hierarchie_autorite`. 
Il est nécessaire de s'assurer que la chaine est active (grâce aux `date_debut` et `date_fin`) et de s'assurer que la donnée n'a pas été supprimée ou historisée (via les champs `deleted_on` et `histo_destruction`).
Il est a noter ici que les matricule SIHAM sont aussi remontés.

```sql
select 
       ahd.agent_id AS AGENT_ID, ahd.autorite_id as AUTORITE_ID, 
       TO_CHAR(ahd.date_debut,'dd/mm/yyyy') as DEBUT, TO_CHAR(ahd.date_fin,'dd/mm/yyyy') as FIN,
       (aagent.prenom || ' ' || coalesce(aagent.nom_usage, aagent.nom_famille)) as AGENT, aaref.id_source AS AGENT_MAT,
       (aautorite.prenom || ' ' || coalesce(aautorite.nom_usage, aautorite.nom_famille)) as AUTORITE, asref.id_source AS AUTORITE_MAT
from agent_hierarchie_autorite ahd
join agent aagent on ahd.agent_id = aagent.c_individu
left join agent_ref aaref on aaref.agent_id = aagent.c_individu
join agent aautorite on ahd.autorite_id = aautorite.c_individu
left join agent_ref asref on asref.agent_id = aautorite.c_individu
where ahd.histo_destruction IS NULL and ahd.deleted_on IS NULL
  and (ahd.date_debut IS NULL OR ahd.date_debut <= now())
  and (ahd.date_fin IS NULL OR ahd.date_fin >= now())
  and aagent.deleted_on IS NULL and aautorite.deleted_on IS NULL
  and aaref.deleted_on IS NULL and aaref.source='SIHAM'
  and asref.deleted_on IS NULL and asref.source='SIHAM'
```

### Lister les supérieur·es et les agent·es associé·es en cours de validité.

De même que pour les autorités à la seule différence que les supérieur·es sont stocké·es dans la table `agent_hierarchie_superieur`.

```sql
select 
       shd.agent_id AS AGENT_ID, shd.superieur_id as SUPERIEUR_ID, 
       TO_CHAR(shd.date_debut,'dd/mm/yyyy') as DEBUT, TO_CHAR(shd.date_fin,'dd/mm/yyyy') as FIN,
       (aagent.prenom || ' ' || coalesce(aagent.nom_usage, aagent.nom_famille)) as AGENT, aaref.id_source AS AGENT_MAT,
       (asuperieur.prenom || ' ' || coalesce(asuperieur.nom_usage, asuperieur.nom_famille)) as SUPERIEUR, asref.id_source AS SUPERIEUR_MAT
from agent_hierarchie_superieur shd
join agent aagent on shd.agent_id = aagent.c_individu
left join agent_ref aaref on aaref.agent_id = aagent.c_individu
join agent asuperieur on shd.superieur_id = asuperieur.c_individu
left join agent_ref asref on asref.agent_id = asuperieur.c_individu
where shd.histo_destruction IS NULL and shd.deleted_on IS NULL
  and (shd.date_debut IS NULL OR shd.date_debut <= now())
  and (shd.date_fin IS NULL OR shd.date_fin >= now())
  and aagent.deleted_on IS NULL and asuperieur.deleted_on IS NULL
  and aaref.deleted_on IS NULL and aaref.source='SIHAM'
  and asref.deleted_on IS NULL and asref.source='SIHAM'
```

### Lister les supérieures actif·ives sans affectations

Il est possible que des chaînes hiérachiques, qui n'auraient pas été bornées dans le temps, n'ayent plus de sens à l'instant t.
Ici, je propose de tester si le ou la  supérieure n'est plus d'affectation en cours (on peut étendre pour les autorités).

```sql
select
    a.c_individu AS "Agent (Matricule)",
    coalesce(a.nom_usage, a.nom_famille) || ' ' || a.prenom AS "Agent (Dénomination)",
    s.c_individu as "Supérieur·e (Matricule)",
    coalesce(s.nom_usage, s.nom_famille) || ' ' || s.prenom AS "Supérieur·e (Dénomination)"
from agent_hierarchie_superieur ahs
join agent a on ahs.agent_id = a.c_individu
join agent s on ahs.superieur_id = s.c_individu
left join agent_carriere_affectation aca on
    (aca.agent_id = s.c_individu AND aca.deleted_on IS NULL AND  coalesce(aca.date_debut, now()) <= now() AND coalesce(aca.date_fin, now()) >= now())
where
    -- Pas annulée en interne dans EMC2 ou dans la source synchronisée
    ahs.histo_destruction IS NULL AND ahs.deleted_on IS NULL
    -- en cours d'activité
AND coalesce(ahs.date_debut, now()) <= now() AND coalesce(ahs.date_fin, now()) >= now()
    -- sans affectation
AND aca.id IS NULL
```

## Entretien professionnel

### Lister les entretiens professionnels d'une campagne et leur état d'avancement

La table `entretienprofessionnel` contient la liste de tous les entretiens professionnels enregistrés dans l'application.
Il est possible d'isoler les entretiens d'une campagne spécifique grâce à la jointure sur la table `entretienprofessionnel_campagne`.

L'état d'avancement de l'entretien est représenté par une instance d'état qui est listé dans la table de _linkage_ `entretienprofessionnel_etat`. Cette table pointe vers une instance qui possède un type d'état (En attente de validation de l'agent·e, Convocation ...).
Attention, les états précédents sont historisés et seul l'état en cours est non historisé ; ainsi pour connaitre l'état courant il faut considérer celui dans la colonne `histo_destruction` est vide. 

Enfin pour récupérer les informations liés à l'agent·e on peut exploiter la jointure avec la table `agent` via la colonne _agent_id_ de la table `entretienprofessionnel`.
À partir de cette table on peut alors piocher les informations nécessaire comme par exemple la structure principale d'affectation.

N.B. : 
* pour les informations sur le responsable de l'entretien on peut exploiter la colonne `responsable_id` dans la table `entretienprofessionnel`
* attention les données synchronisées et retirées auront une valeur dans la colonne deleted_on (à savoir la date de retrait)
* attention les données maîtrisées par EMC2 et supprimées auront un valeur dans la colonne histo_destruction (à savoir la date de suppression)

```sql
select
    a.c_individu as AGENT_ID, concat(a.prenom, ' ', coalesce(a.nom_usage, a.nom_famille)) as AGENT_DENOMINATION,
    s.id as STRUCTURE_ID, s.libelle_court as STRUCTURE_LIBELLE,
    uet.libelle as etat
from entretienprofessionnel e
join entretienprofessionnel_campagne c on e.campagne_id = c.id
left join entretienprofessionnel_etat ee on e.id = ee.entretien_id
left join unicaen_etat_instance uei on ee.etat_id = uei.id
left join unicaen_etat_type uet on uei.type_id = uet.id
join agent a on e.agent = a.c_individu
join agent_carriere_affectation aca on a.c_individu = aca.agent_id
join structure s on aca.structure_id = s.id
where
    c.annee='2023/2024'
and e.histo_destruction IS NULL
and a.deleted_on IS NULL
and aca.date_debut < e.date_entretien AND (aca.date_fin IS NULL OR aca.date_fin > e.date_entretien)
and aca.t_principale = 'O'
and aca.deleted_on IS NULL
and uei.histo_destruction IS NULL
```

### Lister le personnel BIATSS à une date donnée (pendant la campagne)

Comme précédemment on va utiliser la table `agent` et les tables `agent_carriere_affectation` et `agent_carriere_statut`.

```sql
WITH date_reference AS (
    SELECT c.date_debut AS date_ref from entretienprofessionnel_campagne c where c.annee='2023/2024'
)
SELECT
    a.c_individu AS AGENT_ID,
    CONCAT(a.prenom, ' ', COALESCE(a.nom_usage, a.nom_famille)) AS AGENT_DENOMINATION,
    s.id AS STRUCTURE_ID,
    s.libelle_court AS STRUCTURE_LIBELLE
FROM agent a
         JOIN agent_carriere_affectation aca ON a.c_individu = aca.agent_id
         JOIN agent_carriere_statut acs ON a.c_individu = acs.agent_id
         JOIN structure s ON aca.structure_id = s.id
         JOIN date_reference dr ON 1 = 1
WHERE
    a.deleted_on IS NULL
  AND aca.deleted_on IS NULL
  AND aca.date_debut < dr.date_ref AND (aca.date_fin IS NULL OR aca.date_fin > dr.date_ref)
  AND aca.t_principale = 'O'
  AND acs.deleted_on IS NULL
  AND acs.d_debut < dr.date_ref AND (acs.d_fin IS NULL OR acs.d_fin > dr.date_ref)
  AND acs.t_administratif = 'O';
```

### Lister les agents n'ayant pas d'entretien professionnel

On peut maintenant utiliser les deux requêtes précédentes.

N.B.: La page de l'indicateur permet ensuite de faire les filtrages nécessaires par structure ou par agent.

```sql
WITH date_reference AS (
    SELECT c.date_debut AS date_ref from entretienprofessionnel_campagne c where c.annee='2023/2024'
)
SELECT
    a.c_individu AS AGENT_ID,
    CONCAT(a.prenom, ' ', COALESCE(a.nom_usage, a.nom_famille)) AS AGENT_DENOMINATION,
    s.id AS STRUCTURE_ID,
    s.libelle_court AS STRUCTURE_LIBELLE
FROM agent a
         JOIN agent_carriere_affectation aca ON a.c_individu = aca.agent_id
         JOIN agent_carriere_statut acs ON a.c_individu = acs.agent_id
         JOIN structure s ON aca.structure_id = s.id
         JOIN date_reference dr ON 1 = 1
WHERE
    a.deleted_on IS NULL
  AND aca.deleted_on IS NULL
  AND aca.date_debut < dr.date_ref AND (aca.date_fin IS NULL OR aca.date_fin > dr.date_ref)
  AND aca.t_principale = 'O'
  AND acs.deleted_on IS NULL
  AND acs.d_debut < dr.date_ref AND (acs.d_fin IS NULL OR acs.d_fin > dr.date_ref)
  AND acs.t_administratif = 'O'
  AND a.c_individu not in (
    select
        a.c_individu
    from entretienprofessionnel e
             join entretienprofessionnel_campagne c on e.campagne_id = c.id
             left join entretienprofessionnel_etat ee on e.id = ee.entretien_id
             left join unicaen_etat_instance uei on ee.etat_id = uei.id
             left join unicaen_etat_type uet on uei.type_id = uet.id
             join agent a on e.agent = a.c_individu
             join agent_carriere_affectation aca on a.c_individu = aca.agent_id
             join structure s on aca.structure_id = s.id

    where
        c.annee='2023/2024'
      and e.histo_destruction IS NULL
      and aca.date_debut < e.date_entretien AND (aca.date_fin IS NULL OR aca.date_fin > e.date_entretien)
      and aca.t_principale = 'O'
      and aca.deleted_on IS NULL
      and a.deleted_on IS NULL
      and uei.histo_destruction IS NULL
)
```

Pour aller plus loin, la sélection des agents ci-dessus est très/trop rapide. 
Il faudrait considérer les critères d' "exclusion" de la campagne de votre établissement :
* le témoin contrat long (indiquant qu'un agent est en contrat pour au moins 12 moins) : porté par la colonne `t_contrat_long` de la table `agent`.
* des statuts particuliers qui pourrait être exclus (par exemple détachement sortant ou entrant) : voir la liste des témoins disponible dans la table `agent_carriere_statut`.
* un critère d' "ancienneté" sur le poste (par exemple au moins 3 mois en poste pour que l'entretien soit pertinent) : soit via l'affectation  `agent_carriere_affectation` ou le grade `agent_carriere_grade`.
* considérer les situations de blocage ou de forçage : situation noté dans la table `entretienprofessionnel_agent_force`

### Remonter des observations pour une campagne

Les observations étant enregistrées dans chaque entretien professionnel, il peut être commode d'extraire les observations émises par agent et par type d'observation.

**Remarque :** tinymce (l'éditeur de texte enrichi) retourne de l'html ce qui par souci de clarté demande de décoder les caractères accentués et de retirer le balisage. 

```sql
SELECT
    a.c_individu AS matricule, a.nom_usage || ' ' || a.prenom AS denomination, t.libelle AS type,
    trim(decode_html_entities(remove_html_tags(i.observation)) AS observation
FROM entretienprofessionnel ep
JOIN entretienprofessionnel_campagne ec ON ec.id = ep.campagne_id
JOIN agent a ON ep.agent = a.c_individu
JOIN entretienprofessionnel_observation epobs ON ep.id = epobs.entretien_id
JOIN unicaen_observation_observation_instance i ON epobs.observation_id = i.id
JOIN unicaen_observation_observation_type t ON i.type_id = t.id
WHERE ec.annee = '2025/2026' and i.histo_destruction IS NULL and ep.histo_destruction IS NULL ORDER BY a.c_individu
```

Cet indicateur peut avoir un intérêt à chaque campagne et peut être exprimer sous la forme d'un indicateur de campagne en remplacant `ec.annee = '2025/2026'` par `ec.id = :campagne`

## Indicateurs permettant l'extraction depuis les CREP et les CREF

### Avant propos sur les données stockées

Les CREP et les CREF utilisent des `Autoform` qui sont modifiables/paramètrables depuis l'administration de l'application (Administration > Formulaires).

Les données sont structurées comme le montre le diagramme ci-dessous.
<img width="1080" height="652" alt="autoform" src="https://github.com/user-attachments/assets/ac053401-1f27-4b1b-a8b1-a3ecc158c9a7" />

Les données associées au CREP sont dans l'instance pointée par `formulaire_instance` et celle du CREF dans l'instance pointée par `formation_instance`.


Dans les formulaires associés, certains champs sont étiquetés avec des mots clés. 
Ces mots clés sont déjà utilisés dans la partie template et peuvent être utilisés pour les récupérer dans un indicateur.
<img width="1120" height="377" alt="Capture d’écran du 2026-09-11 11-16-09" src="https://github.com/user-attachments/assets/c46931f4-1179-481c-90a0-1a2eb131ca89" />

Ici sur cette exemple le champ "Réalisation des objectifs de l’année écoulée" et étiqueté par les mots clés `CREP` et `réalisation.
Ainsi pour récupérer toutes les données associées à ces champs pour la campagne 2025/2026 ont peut utiliser la requête suivante :

```sql
SELECT
    r.reponse as réponse
FROM unicaen_autoform_formulaire_reponse r
 JOIN unicaen_autoform_champ c ON c.id = r.champ
 JOIN entretienprofessionnel e ON e.formulaire_instance = r.instance
 JOIN entretienprofessionnel_campagne ec ON e.campagne_id = ec.id
 JOIN agent a ON a.c_individu = e.agent
WHERE ec.annee = '2025/2026'
  AND c.mots_clefs ILIKE '%CREP;realisation%'
  AND r.reponse IS NOT NULL
  AND e.histo_destruction IS NULL -- l'entretien n'a pas été annulé
  AND r.histo_destruction IS NULL -- la réponse n'a pas été changée
```

### Récupération de la liste des formations demandées par les agents lors d'une campagne

Si vous utilisez le formulaire par défaut ce champ est étiqueté par les mots clés `CREF` et `4.1`.
Ce champ est un champ extensible avec chaque réponse séparée par `|` et les éléments par `###`.

Cette requête récupère dans un premier temps les réponses pour ce champ dans le WITH.
Le SELECT sous le WITH permet de dépouiller les réponses pour les rendre lisible.

```sql
WITH reponse AS (
    SELECT
      a.c_individu AS identifiant,
      concat(a.nom_usage, ' ', a.prenom) AS agent,
      c.libelle AS champ,
      trim(decode_html_entities(r.reponse)) AS reponse
    FROM unicaen_autoform_formulaire_reponse r
      JOIN unicaen_autoform_champ c ON c.id = r.champ
      JOIN entretienprofessionnel e ON e.formation_instance = r.instance
      JOIN entretienprofessionnel_campagne ec ON e.campagne_id = ec.id
      JOIN agent a ON a.c_individu = e.agent
    WHERE ec.annee = '2025/2026'
      AND c.mots_clefs ILIKE '%CREF;4.1%'
      AND r.reponse IS NOT NULL
      AND trim(r.reponse) <> ''
      AND r.histo_destruction IS NULL
      AND e.histo_destruction IS NULL
)
SELECT
    identifiant,
    agent,
    champ,
    split_part(person, '###', 1) AS Libellé,
    split_part(person, '###', 2) AS Type,
    split_part(person, '###', 3) AS Origine,
    split_part(person, '###', 4) AS Durée
FROM reponse r
CROSS JOIN LATERAL unnest(string_to_array(r.reponse, '|')) AS person
where split_part(person, '###', 1) <> ''
```


