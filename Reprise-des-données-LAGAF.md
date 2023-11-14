# Prérequis 

Afin de pouvoir reprendre les données de LAGAF il est nécessaire de récupérer le fichier ACCESS de la base de données associé à votre instance de LAGAF.

Ce fichier se trouve **TODO voir avec le pôle application**.

Dans la suite ce fichier sera nommé `Source700.mdb` (qui est le nom du fichier dans l'instance Caennaise).

# Exportation des données 

## Les utilitaires de mdbtools et utilisations basiques

`mdbtools` est un ensemble d'utilitaire permettant de transformer une base de données ACCESS en csv. 
Sous les distributions debian et ubuntu cette suite d'utilitaire est packagée dans `apt`.

Parmi les outils de `mdbtools`, nous utiliserons les outils suivants : 

1. `mdb-tables` : liste les tables d'une base de données ACCESS
2. : exporte au format ...

## Les tables de LAGAF

En utilisant `mdb-tables` sur l'extraction du modèles ACCESS, on obtient le listing suivant : 

```bash
user@machine:~$ mdb-tables Source700.mdb 
fl0010TablesParameters TAction TAnimation TAnneeCongé TBap TBudgetEffectif TCharges TDemande TDemandeCF TDemandeEnLigne TDiplôme TDomaine TEmployeur TEtablisst TInscription TIntervenant TLieu TNatureContrat TPlage TPrésence TPrestataire TPrestation TService TServiceUtilisateur TSession TSpécialisation TSpécialité TStagiaire TStatFP_Tab2 TStatFPTab5 TStatFPTab5_CFCB TStatut1 TStatut2 TStatut3 TStatut3_3_lignes TStatut3_maj TStatutPrestataire TTableStatFP TTarifHoraire TThemeHygieneSecu TTypeFormation fl0020DatabaseUpdates TComposante TSéance TSpécialitéBap TStatut2_maj TTheme
```

## Transformer une table en csv

En utilisant `mdb-export` il est possible de réaliser l'exportation d'une table en un fichier csv (qui sera lu par EMC2 ensuite).

```bash
user@machine:~$ mdb-export Source700.mdb TTheme
Thème,TypeForm1
"Accueil - sensibilisation à l'environnement professionnel","Thème 01"
"Achats publics","Thème 03"
"Développement durable","Thème 10"
"Europe","Thème 09"
"Formations linguistiques","Thème 08"
"Formations techniques spécifiques aux missions de chaque ministère","Thème 11"
"Gestion et suivi des politiques publiques","Thème 04"
"Informatique","Thème 07"
"Management - Gestion des Ressources Humaines","Thème 02"
"Service aux usagers","Thème 12"
"Techniques administratives et bureautique","Thème 06"
"Techniques juridiques","Thème 05"
```

Pour enregistrer cet export, il suffit de rediriger la sortie standard dans un fichier.

```bash
user@machine:~$ mdb-export Source700.mdb TTheme > Theme.csv
```

# Importer les données LAGAF dans EMC2/Mes Formations

Pour chacune des tables lister ci-dessus, il est nécessaire de réaliser une extraction et de sauvegarder celle-ci dans un fichier `csv` (bien nommé, car EMC2 ne permet pas de paramétrer le nom de ces fichiers du fait de la nature unitaire de cette importation de donnée).


| Table access | Contenu | Nom du fichier d'export |
|---|---|
| TTheme | thèmes de formation | Theme.csv |
| TAction | actions de formation | Action.csv |
| TTheme | Theme.csv |
| TTheme | Theme.csv |
| TTheme | Theme.csv |

Parmi celle-ci nous utiliserons les tables : 
- `TTheme` : contient les thèmes de formation
- `TAction` : contient les actions de formation
- `TSession` : contient les sessions de formation
- `TSéance` : contient les séances d'une session
- `TPlage` : contient les plages d'une séance
- `TStagiaire` : contient les stagiaires
- `TInscription` : contient les inscriptions
- `TPrésence` : contient les présences

Il faudra déposer ces fichiers dans le répertoire `upload/Source700_020922` à la racine de projet.

_**TODO : mieux positionner ce répertoire.**_


