# Partage d'indicateurs

Page recensant de indicateurs utilisés par des établissements pouvant être repris.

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

## Formations

### Action de formations ayant des abonnements

L'idée est de pouvoir repérer les actions de formation pour lesquels ils seraient utile de proposer une nouvelle session de formation.

```sql
select 
    max(f.id) as id, 
    max(f.libelle) as libelle, 
    count(*) as nb
from formation_formation_abonnement a
join formation f on a.formation_id = f.id
group by formation_id
```

Il est possible de compléter cela en indiquant un seuil minimal d'abonnement (à UCN on envisage un minimum de six abonnements).

### Absences non justifiées

Le but est d'identifier des agents "souvent" absents à des formations sans raison. 

```sql
select
    concat (coalesce(max(a.nom_usage), max(s.nom)), ' ', coalesce(max(a.prenom), max(s.prenom))) as Denimination,
    max(f.libelle) as Formation,
    array_agg(seance.jour) as seance
from formation_presence fp
join formation_inscription fi on fp.inscription_id = fi.id
join formation_instance session on fi.session_id = session.id
join formation f on session.formation_id = f.id
left join agent a on fi.agent_id = a.c_individu
left join formation_stagiaire_externe s on fi.stagiaire_id = s.id
left join formation_seance seance on session.id = seance.instance_id
where 
    statut = 'ABSENCE_NON_JUSTIFIEE'
and seance.jour > CURRENT_DATE - INTERVAL '1 year'
group by inscription_id
```

Ici la fenêtre glissante est de 1 an, libre aux établissements de modifier cette fenêtre glissante.

## Bilbiothèque UniCaen

### Macros et usages de celles-ci

```sql
SELECT
    count(urt.code) as nb_usage,
    urm.code as macro_code,
    array_agg(urt.code) as templates
FROM  unicaen_renderer_macro urm
left JOIN unicaen_renderer_template urt
                 ON (urt.document_corps LIKE concat('%',urm.code,'%') OR urt.document_sujet LIKE concat('%',urm.code,'%'))
group by urm.code
```

