# Prérequis 

Afin de pouvoir reprendre les données de LAGAF il est nécessaire de récupérer le fichier ACCESS de la base de données associé à votre instance de LAGAF.

Ce fichier se trouve **TODO voir avec le pôle application**.

Dans la suite ce fichier sera nommé `Source700.mdb` (qui est le nom du fichier dans l'instance Caennaise).

# Les utilitaires de mdbtools et utilisations basiques

`mdbtools` est un ensemble d'utilitaire permettant de transformer une base de données ACCESS en csv. 
Sous les distributions debian et ubuntu cette suite d'utilitaire est packagée dans `apt`.

Parmi les outils de `mdbtools`, nous utiliserons les outils suivants : 

1. `mdb-tables` : liste les tables d'une base de données ACCESS
2. : exporte au format ...

# Les tables de LAGAF

En utilisant `mdb-tables` sur l'extraction du modèles ACCESS, on obtient le listing suivant : 

```bash
user@machine:~$mdb-tables Source700.mdb 
fl0010TablesParameters TAction TAnimation TAnneeCongé TBap TBudgetEffectif TCharges TDemande TDemandeCF TDemandeEnLigne TDiplôme TDomaine TEmployeur TEtablisst TInscription TIntervenant TLieu TNatureContrat TPlage TPrésence TPrestataire TPrestation TService TServiceUtilisateur TSession TSpécialisation TSpécialité TStagiaire TStatFP_Tab2 TStatFPTab5 TStatFPTab5_CFCB TStatut1 TStatut2 TStatut3 TStatut3_3_lignes TStatut3_maj TStatutPrestataire TTableStatFP TTarifHoraire TThemeHygieneSecu TTypeFormation fl0020DatabaseUpdates TComposante TSéance TSpécialitéBap TStatut2_maj TTheme
```
Parmi celle-ci nous utiliserons les tables : 
- `TTheme` : contient les thèmes de formation
- `TAction` : contient les actions de formation
- `TSession` : contient les sessions de formation
- `TSéance` : contient les séances d'une session
- `TPlage` : contient les plages d'une séance
- `TStagiaire` : contient les stagiaires
- `TInscription` : contient les inscriptions
- `TPrésence` : contient les présences


