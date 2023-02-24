

L'application Keycloak est dans le répertoire `auth` du repository. Pour rappel, le pattern utilisé est un monorepo.
[Plus de details sur la page de documentation Scalingo sur le sujet](https://scalingo.com/blog/monorepo)


La Documentation officielle a été suivie pour la création de assets de Keycloak dans le répertoire `/auth`
[Guide d'installation de Scalingo](https://scalingo.com/blog/guide-to-deploy-keycloak-on-scalingo)

Dans scalingo, il faut suivre les étapes suivantes :
 
Pour l'env de DEV:
1. Création d'un application
1. Ajout d'un addon PostgreSQL
1. Créer les variables d'environnement dans les variables d'env (cf annexe)
1. Lancer le déploiement (git push sur scalingo) 
`git push scalingo-keycloak <local_branche>:master`

ANNEXES

Liste de variables d'env:
```BUILDPACK_URL=https://github.com/Scalingo/buildpack-jvm-common
KC_HTTPS_PORT=443
KC_HTTP_PORT=$PORT
KC_PROXY=edge
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=<MON_MOT_DE_PASSE>
PROJECT_DIR=auth
```

## à copier dans le `/auth/README.md` 