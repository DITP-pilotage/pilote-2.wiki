## Checklist de diagnostic d'un soucis sur l'application

La liste ci-dessous n'est pas exhaustive ni prescriptive, c'est une base de réflexion. Suivez ce qui semble pertinent en fonction du contexte. Quelles hypothèses souhaitez-vous confirmer ? Quelles hypothèses souhaitez-vous écarter ?

- Observer le problème sur l'application
    - Est-ce qu'il y a une erreur dans la console du navigateur ?
- Aller sur le dashboard Scalingo
    - Regarder le status et les logs du déploiement le plus récent, et / ou des déploiements précédents
        - Est-ce que les logs révèlent une erreur, une étape étonnante / imprévue ?
        - Est-ce que le `prisma generate` du hook `postinstall` s'est bien passé ?
        - Comparer avec un déploiement antérieur dont on pense qu'il s'est bien passé
        - Est-ce que des variables d'environnement ont changé récemment ?
    - Est-ce que les métriques de CPU et de RAM sont "habituelles" ? Comparer avec les 24 ou 72 dernières heures par ex.
    - Aller sur les logs applicatifs (logs des containers web, router, et manager)
        - Est-ce qu'il y a des logs d'erreur ? Est-ce que des nouveaux logs d'erreurs apparaissent quand on reproduit le problème ?
        - Au moment du déploiement, est-ce que le `postdeploy` indique les bons logs ? Est-ce que les migrations Prisma `prisma migrate` se sont bien passées ?
        - On peut remonter plus loin dans le temps en récupérant les logs par le cli scalingo : `scalingo --region osc-fr1 --app pilote-ppg logs --lines 100000` 
    - Aller sur le dashboard Postgres
        - Est-ce que les métriques de CPU et de RAM sont "habituelles" ?
        - Est-ce qu'il y a des logs d'erreur ?
- Avec le cli Scalingo
    - Est-ce qu'on peut se connecter à la base PG ?
    - Parfois, se connecter à un container one-off peut apporter des infos, comme permettre de voir le résultat du prisma generate par exemple.
    - Est-ce que je peux ouvrir un tunnel vers la base Scalingo de l'application et lancer mon application en locale sur cette base, avec la même version du code ? Est-ce que je reproduis le problème ?
- On peut aussi contacter le support Scalingo par le chat intégré au dashboard (petite icône bleue en forme de bulle BD en bas à droite), ils peuvent nous aider à comprendre plus vite les soucis entre éléments de la plateforme, et parfois il y a même des erreurs infra de leur côté qu'ils sont les seuls à pouvoir trouver et corriger.
    - Note : dire qu'on travaille sur l'app `pilote.ditp/pilote-ppg`
