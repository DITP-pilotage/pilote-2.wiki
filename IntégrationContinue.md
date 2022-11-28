Nous souhaitons tendre à l'intégration continue, c'est à dire intégrer notre travail le plus souvent possible.

### Définitions

Nous utilisons la définition donnée par cet article de Martin Fowler :

- [Continuous Integration][ci]

[ci]: https://martinfowler.com/articles/continuousIntegration.html

### Implémentation

Pour cela, nous souhaitons entre autres faire une passe de vérifications automatisées sur notre code sur toutes les branches en cours de développement. L'outil que nous utilisons est [GitHub Actions][ga].

[ga]: https://docs.github.com/en/actions

Les résultats de ces vérifications sont disponibles ici :

- https://github.com/DITP-pilotage/pilote-2/actions

Nos vérifications automatiques comprennent des linters qui vérifie des règles prédéfinies sur le code, et des tests automatisés, qui exécutent le code.

Ces tests automatisés se divisent en plusieurs catégories.

Côté backend par exemple, on trouve les [[TestsUnitaires]], qui n'ont pas besoin de base de données ni d'appels HTTP pour s'exécuter, et des tests d'intégration avec la base de données.

Les tests unitaires sont simples à configurer dans GitHub Actions.

Pour les tests d'intégration nécessitant une base de donnée (essentiellement les tests de [[Repository]]), la configuration nécessite de s'intéresser à la configuration d'une base de donnée dans les workflows GitHub Action.

- [Learn GitHub Actions](https://docs.github.com/en/actions/learn-github-actions)
- [About Service Containers](https://docs.github.com/en/actions/using-containerized-services/about-service-containers)
- [Creating Postgres Service Containers](https://docs.github.com/en/actions/using-containerized-services/creating-postgresql-service-containers)

Au jour de la rédaction de cette page (2022-11-28), ce travail est en cours de réalisation.