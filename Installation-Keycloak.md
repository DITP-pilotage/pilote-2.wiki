La Documentation officielle a été suivie pour la création de assets de Keycloak dans le répertoire `/auth` du repository. Pour rappel, le pattern utilisé est un monorepo (voir références en fin d'article).

Voir aussi :

- [/auth/README.md](/DITP-pilotage/pilote-2/blob/main/auth/README.md)

## Installation dans une app scalingo

Nous avons suivi les étapes suivantes.
 
Pour l'env de DEV:

1. Création d'un application
1. Ajout d'un addon PostgreSQL
1. Créer les variables d'environnement dans les variables d'env (cf annexe)
1. Ajouter la remote URL Git de l'application Scalingo cible, en la nommant par exemple `scalingo-keycloak`
1. Lancer le déploiement en faisant un git push sur le remote Scalingo, par exemple `git push scalingo-keycloak <local_branche>:master`

Note : comme l'application Keycloak a vocation à être stable, et que nous développons sur un monorepo, nous avons préféré ne pas déclencher de redéploiement à chaque push et conserver ce déploiement manuel. Ça évite de déclencher un redéploiement de l'IAM à chaque changement de la WebApp par exemple.

Variables d'env à configurer sur l'application Scalingo :

```ini
BUILDPACK_URL=https://github.com/Scalingo/buildpack-jvm-common
KC_HOSTNAME_URL=https://dev-keycloak-ditp.osc-fr1.scalingo.io
KC_HTTPS_PORT=443
KC_HTTP_PORT=$PORT
KC_PROXY=edge
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=<MON_MOT_DE_PASSE>
PROJECT_DIR=auth
```

## Point d'attention

Attention, dans le guide Scalingo ci-dessous ils donnent une commande qui ne fonctionne pas correctement pour le Procfile :

```
web: bash /app/create-env.sh && /app/bin/kc.sh start-dev
```

Mais ça ne fonctionne pas silencieusement, les variables du script `create-env.sh` ne sont pas visibles pour la suite de la commande et ça ne crée pas le lien Keycloak / base de données => Keycloak fonctionne en RAM sans doute, et on a perdu les realms et conf à l'occasion d'un redeploy.

On l'a corrigé en mettant dans le Procfile :

```
web: bash -c 'source /app/create-env.sh && /app/bin/kc.sh start-dev'
```

## Références

- Guide to deploy Keycloak on Scalingo (voir point d'attention ci-dessus) ~ https://scalingo.com/blog/guide-to-deploy-keycloak-on-scalingo
- Deploying multiple apps from a mono repository on Scalingo ~ https://scalingo.com/blog/monorepo


