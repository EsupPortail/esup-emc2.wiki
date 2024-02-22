# Partage d'indicateurs

Page recensant de indicateurs utilisés par des établissements pouvant être repris.

## Formations

### Action de formations ayant des abonnements

L'idée est de pouvoir repérer les actions de formation pour lesquels ils seraient utile de proposer une nouvelle session de formation.

```sql
select max(f.id) as id, max(f.libelle) as libelle, count(*) as nb
from formation_formation_abonnement a
join formation f on a.formation_id = f.id
group by formation_id
```

Il est possible de compléter cela en indiquant un seuil minimal d'abonnement (à UCN on envisage un minimum de six abonnements).