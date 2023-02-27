## Installation Keycloak

La Documentation officielle a été suivie pour la création de assets de Keycloak dans le répertoire `/auth` du repository. Pour rappel, le pattern utilisé est un monorepo (voir références ci-dessous).

Voir aussi :

- [/auth/README.md](/DITP-pilotage/pilote-2/blob/main/auth/README.md)

## Installation dans une app scalingo

Nous avons suivi les étapes suivantes.
 
Pour l'env de DEV:

1. Création d'un application
1. Ajout d'un addon PostgreSQL
1. Créer les variables d'environnement dans les variables d'env (cf annexe)
1. Lancer le déploiement (git push sur scalingo) 
`git push scalingo-keycloak <local_branche>:master`


### Références

- Guide to deploy Keycloak on Scalingo ~ https://scalingo.com/blog/guide-to-deploy-keycloak-on-scalingo
- Deploying multiple apps from a mono repository on Scalingo ~ https://scalingo.com/blog/monorepo

### ANNEXES

Liste de variables d'env:
```ini
BUILDPACK_URL=https://github.com/Scalingo/buildpack-jvm-common
KC_HTTPS_PORT=443
KC_HTTP_PORT=$PORT
KC_PROXY=edge
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=<MON_MOT_DE_PASSE>
PROJECT_DIR=auth
```

