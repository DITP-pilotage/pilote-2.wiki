
    Choisir le commit à mettre en prod
    Vérifier l'état souhaité des nouvelles feature flip
    Vérifier que le commit à mettre en prod fonctionne en dev (passe fonctionnelle rapide)
    Est-ce l'ancien code va fonctionner avec les nouvelles données (migrations et import de données)
    Est-ce le nouveau code va fonctionner avec les anciennes données (migrations et import de données)
    Décider si on met les nouvelles données avant le nouveau code ou l'inverse ?
    Vérifier que la prod qu'on va remplacer est fonctionnelle avant de mettre en prod


- Choisir le commit à mettre en prod en fonction du Trello (colonne "À mettre en Prod")
    - Vérifier qu'un commit non souhaité n'est pas inclus (si ça arrive, décider du plan à suivre, dans l'idéal&nbsp;: on le valide et on le met aussi en prod)
- Vérifier l'état souhaité des nouvelles feature flip
- Vérifier si des variables d'environnement doivent être ajoutées ou modifiées sur l'environnement de prod
- Vérifier si les données doivent être mise à jour
- Est-ce l'ancien code va fonctionner avec les nouvelles données (migrations et import de données) ?
- Est-ce le nouveau code va fonctionner avec les anciennes données (migrations et import de données) ?
- Décider si on met les nouvelles données avant le nouveau code ou l'inverse ?
- Préparer en amont la mise à jour de données si nécessaire
- Annoncer la mise en prod sur Tchap et Mattermost
- ⚠️ Vérifier que l'application de prod fonctionne ~ On ne met pas en prod sur une application cassée ⚠️
- ⚠️ Vérifier que le Keycloak de prod fonctionne ~ se déconnecter et se reconnecter ⚠️
- Pusher le bon commit sur le remote de `prod-pilote-ditp` sur la branche master du remote :
    - exemple : `git push prod-pilote-ditp a61d0c9c:master --no-verify --force`
- Surveiller le déroulement du déploiement (visible dans le shell ou sur l'interface d'admin Scalingo)
- Une fois la nouvelle version démarrée, vérifier que l'application de production fonctionne
- Mettre à jour les données si nécessaire
- Vérifier qu'un changement déployé fonctionne comme attendu
- Annoncer que la mise en prod est terminée sur Tchap et Mattermost