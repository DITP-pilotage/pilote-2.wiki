## Description de l'incident

Jeudi dernier, nous avons mis en production la liste des projets structurants et leur page détaillée.

Ce lundi, nous avons observé en production que certaines pages détaillées de projets structurants ne s'affichaient pas, affichant un unique message d'erreur à la place.

En début d'après-midi nous avons monté une équipe de quatre personnes rassemblant les compétences nécessaires, ce qui a permis de comprendre le problème et de le corriger.

## Impacts

Certaines personnes n'ont pas pu consulter leurs page de projet structurant, dans la grande majorité entre 13 h et 14 h 30 aujourd'hui.

## Métriques

Dans les logs, on observe 10 erreurs le 16 juin au soir, et 160 erreurs aujourd'hui entre 13 h et 14 h 30.
- 59 erreurs portent sur le code projet structurant qui nous a servi à diagnostiquer le problème,
- deux autres projets structurants remontent 18 et 15 erreurs respectivement
- ce qui laisse environ 80 occurrences d'erreurs réparties sur une 15 autres codes de projets structurants, qui affichent une occurrence d'erreurs entre 5 et 10.

## Informations complémentaires

R.A.S.

## Faits et Timeline

Voir description et métriques ci-dessus.

## Causes identifiées de l'incident

La table `indicateur_projet_structurant` en prod avait les bons champs, mais pas le bon type pour la colonne `projet_structurant_code`. Le type de ce champ demandé par les migrations était `texte`, et le type dans la base était `bigint`.

On observait alors l'erreur suivante dans les logs :
```
2023-06-19 14:16:50.029256251 +0200 CEST [web-1] PrismaClientKnownRequestError:
2023-06-19 14:16:50.029260841 +0200 CEST [web-1] Invalid `prisma.indicateur_projet_structurant.findMany()` invocation:
2023-06-19 14:16:50.029261643 +0200 CEST [web-1] Error converting field "projet_structurant_code" of expected non-nullable type "String", found incompatible value of "1001".
2023-06-19 14:16:50.029262243 +0200 CEST [web-1] at fn.handleRequestError (/app/node_modules/@prisma/client/runtime/library.js:174:6477)
2023-06-19 14:16:50.029262640 +0200 CEST [web-1] at fn.handleAndLogRequestError (/app/node_modules/@prisma/client/runtime/library.js:174:5907)
2023-06-19 14:16:50.029351022 +0200 CEST [web-1] at fn.request (/app/node_modules/@prisma/client/runtime/library.js:174:5786)
2023-06-19 14:16:50.029351648 +0200 CEST [web-1] at async t._request (/app/node_modules/@prisma/client/runtime/library.js:177:10477)
2023-06-19 14:16:50.029352151 +0200 CEST [web-1] at async IndicateurProjetStructurantSQLRepository.récupérerParProjetStructurant (/app/.next/server/chunks/9426.js:2627:29)
2023-06-19 14:16:50.029352537 +0200 CEST [web-1] at async getServerSideProps (/app/.next/server/pages/projet-structurant/[id].js:549:40) {
2023-06-19 14:16:50.029352923 +0200 CEST [web-1] code: 'P2032',
2023-06-19 14:16:50.029353383 +0200 CEST [web-1] clientVersion: '4.12.0',
2023-06-19 14:16:50.029353758 +0200 CEST [web-1] meta: {
2023-06-19 14:16:50.029354138 +0200 CEST [web-1] field: 'projet_structurant_code',
2023-06-19 14:16:50.029417355 +0200 CEST [web-1] expected_type: 'String',
2023-06-19 14:16:50.029417995 +0200 CEST [web-1] found: '1001'
2023-06-19 14:16:50.029418422 +0200 CEST [web-1] }
2023-06-19 14:16:50.029418863 +0200 CEST [web-1] }
```

Accessoirement, cette table n'avait pas non plus de contraintes `not null` pour les champs `id`, `nom`, et `projet_structurant_code`.

## Autres problèmes rencontrés pendant l'incident

Une fois la correction ci-dessous appliquée, on a dû redémarrer l'application car le schéma PostGres avait changé, ce qui a demandé de renouveler les connexions PostGres utilisées par l'application (car celles-ci mettent en cache des query plan qui dépendent de la structure des tables) .

## Ce qui a fonctionné correctement

On a vu que :
- les indicateurs de projets structurants n'étaient pas utilisables en prod
- la table en prod avait plusieurs problèmes de structure
- reconstruire la table en prod ne nécessitait de jouer que trois scripts sql de migration (voir ci-dessous).
- il était important de réaligner la structure de la table de prod avec ce qui était attendu au sortir des migrations
- ces migrations ayant été marquées comme faite dans la table `_prisma_migrations`, relancer les migrations n'aurait pas corrigé le pb

Dans ce cas, l'option que nous avons suivi et qui a fonctionné a été de :
- supprimer la table `indicateur_projet_structurant` en prod (avec un drop et pas un truncate)
- rejouer en prod les trois fichiers de migrations de cette table récente :
    - src/database/prisma/migrations/20230510150059_creation_table_indicateur_projet_structurant/migration.sql
    - src/database/prisma/migrations/20230607095609_ajout_colonnes_avancement_indicateur_projet_structurant/migration.sql
    - src/database/prisma/migrations/20230609140228_ajout_colonne_projet_structurant_id_table_indicateur_projet_structurant/migration.sql

Note : il est important qu'après ce genre d'opération, on retrouve la cohérence avec ce qui est indiqué comme fait dans `_prisma_migrations` et la structure réelle des tables.

## Contre mesures

Maintenant que nous avons une dev sur laquelle nous pouvons appliquer les imports de data, nous pourrions à minima voir ces problèmes en dev à l'avenir.


## Plan d’actions

Toujours tester l'adéquation entre code et data sur dev, ce qui n'est possible que depuis quelques jours.

Nous avions aussi pensé à automatiser une vérification de la cohérence du schémas entre migrations et import de données, il y a plusieurs mois, mais faute de temps nous n'avons pas les moyens de réaliser cette amélioration.