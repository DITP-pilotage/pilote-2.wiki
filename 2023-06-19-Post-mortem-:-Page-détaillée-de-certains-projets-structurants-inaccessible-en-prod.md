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

## Autres problèmes rencontrés pendant l'incident
## Ce qui a fonctionné correctement
## Contre mesures
## Plan d’actions