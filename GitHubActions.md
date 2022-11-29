GitHub Actions est un outil d' [[IntégrationContinue]] fournit par GitHub.

- https://docs.github.com/en/actions

GitHub Actions s'appuie sur la notion d'actions et de workflows, configurés par des fichiers dans le répertoire .github :

- https://github.com/DITP-pilotage/pilote-2/tree/main/.github

Pour les tests d'intégration nécessitant une base de donnée (essentiellement les tests de [[Repository]]), le job des tests nécessite de configurer un service Postgres tournant dans un container.

- [Learn GitHub Actions](https://docs.github.com/en/actions/learn-github-actions)
- [About Service Containers](https://docs.github.com/en/actions/using-containerized-services/about-service-containers)
- [Creating Postgres Service Containers](https://docs.github.com/en/actions/using-containerized-services/creating-postgresql-service-containers)

Tips :

- Dans une step d'un job, si une tâche npm doit lancer un script à partir d'un fichier, par exemple le script "scripts/test_ci.sh", on ne peut pas faire "scripts/test_ci.sh", on doit préfixer la commande par "bash" : `bash scripts/test_ci.sh`
- La commande `prisma migrate reset` ne s'exécute pas si elle n'est pas dans une session interactive, ajouter l'option "--force" : `prisma migrate reset --force`
- Si on utilise le cli "dotenv", bien séparer la commande dotenv de la suite avec "--", sinon les options seront passées à la commande "dotenv", par exemple :
    - :-1: `dotenv -e .env.ci prisma migrate reset --force`
    - :+1: `dotenv -e .env.ci -- prisma migrate reset --force`
- On a choisi de faire tourner le job des tests sur le runner car quand on le faisait tourner dans un container, celui-ci ne récupérait pas le cache des jobs précédent qui tournent sur le runner également (utiliser le cache raccourcis beaucoup les étapes npm install etc.).

Questions :

- Est-ce qu'on utilise l'image docker Scalingo pour le PG de tests ? Seb : je n'ai pas réussi à la faire démarrer :shrug: 