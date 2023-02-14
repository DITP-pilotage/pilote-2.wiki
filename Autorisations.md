Cette page documente les explorations pour concevoir les autorisations de l'application.

### Tests de performance

#### Modélisation simple des autorisations

```
model chantier_permission {
  user_id String
  chantier_id String
  scope String[]

  @@id([user_id, chantier_id])
}
```

#### Génération d'autorisations

Création de 4000 utilisateurs avec chacun une autorisation sur 100 chantiers personnalisés (soit 400_000 lignes).

```sql
delete from chantier_permission where user_id like('%example.com');
with
    numbers as (
        select cast(s.n as text) as n from generate_series(1, 4000) s(n)
    ),
    username as (
        select concat('user_',n, '@example.com') as name
        from numbers
    ),
    chantier_id as (
        select distinct id from chantier
    )
insert into chantier_permission(user_id, chantier_id, scope)
select u.*, c.id, array['read', 'edit']
from username u
cross join (select * from chantier_id order by random() limit 100) c
```

#### Selection des chantiers autorisés pour un utilisateur

```bash
psql service=ppg -P pager=off -c "select distinct id from chantier inner join chantier_permission cp on cp.chantier_id = chantier.id where user_id = 'user_1@example.com'"
```

Temps pour cette sélection à travers le shell : environ 25 ms.