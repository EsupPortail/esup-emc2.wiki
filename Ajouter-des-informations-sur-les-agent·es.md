# Ajouter des informations sur les agent·es

## Matricules et autres identifiants

À Caen, les identifiants internes proviennent de notre référentiel commun, OCTOPUS.
Une demande formulée par les ressources humaines consiste à pouvoir également intégrer le matricule SIHAM.
De manière similaire, l'Université de Toulon souhaite intégrer le NUMEM.

Pour répondre à ces besoins, la table `AGENT_REF` a été ajoutée afin de permettre le stockage de ces différents matricules et identifiants.

### Structure de cette table

Tous ces identifiants sont stocké dans la table `AGENT_REF` qui a la structure suivante : 
* `id` : identifiant unique sous la forme d'un `varchar(256)` (clef primaire)
* `agent_id` : identifiant de l'agent·e qui porte le matricule (clef étrangère référencant c_individu de la table agent)
* `source` : source du matricule `varchar(256)` (par exemple SIHAM, NUMEN, ...)
* `id_source` : metricule ou identifiant

Puis les colonnes associées à l'historisation : `created_on`, `updated_on`, `deleted_on`, `source_id`, `id_orig`.

**NB:** la clef primaire qui est utilisé à caen est la concaténation suivante : `agent_id || '_' || source || '_' || id_source`

### Affichage de ces informations dans l'application


### Synchronisation



