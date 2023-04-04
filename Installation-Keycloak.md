La Documentation officielle a été suivie pour la création de assets de Keycloak dans le répertoire [/auth/](/DITP-pilotage/pilote-2/blob/main/auth/) du repository. Pour rappel, le pattern utilisé est un monorepo (voir références en fin d'article).

Voir aussi :

- [/auth/README.md](/DITP-pilotage/pilote-2/blob/main/auth/README.md)

## Installation dans une app scalingo

Nous avons suivi les étapes suivantes.
 
Pour l'env de DEV:

1. Création d'un application
1. Ajout d'un addon PostgreSQL
1. Créer les variables d'environnement dans les variables d'env (cf. ci-dessous)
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

Une fois l'instance créée et la base initialisée, on peut désactiver les variables d'env `KEYCLOAK_ADMIN*` pour que Keycloak n'essaie pas de recréer l'utilisateur admin à chaque déploiement (à vérifier). Par exemple en les préfixant par un `X` : `XKEYCLOAK_ADMIN`

## Conf initiale dans l'interface admin

Dans l'interface admin, créer le Realm DITP et basculer dessus.

Dans la configuration du realm, créer un client pilote, avec description "Pilote webapp".

![Screenshot from 2023-03-03 10-59-22](https://user-images.githubusercontent.com/7529/223061013-9c55ec18-9e0b-4af2-8803-392274018bae.png)

Cocher "Client authentication", "Standard flow", "Direct access grants" et laisser le reste décoché.

![Screenshot from 2023-03-03 10-59-14](https://user-images.githubusercontent.com/7529/223060503-e6b3135b-8d60-4df4-92da-6279fd05bd1d.png)

Configurer les valeurs suivantes (adapter les URIs à votre cas) :
- "Valid redirect URIs": `https://dev-pilote-ditp.osc-fr1.scalingo.io/api/auth/*`
- "Valid post logout redirect URIs" (à vérifier) : `https://dev-pilote-ditp.osc-fr1.scalingo.io/api/auth/*`
- "Web origins" : `https://dev-pilote-ditp.osc-fr1.scalingo.io`

![Screenshot from 2023-03-03 11-01-12](https://user-images.githubusercontent.com/7529/223061193-516a13ba-727d-4cbd-8771-726adf8e071c.png)

Dans le menu Users, créer un utilisateur dans keycloak pour qu'on puisse se connecter sur la webapp, et lui ajouter un credential de type password.

Dans la webapp, vérifier les variables d'env `KEYCLOAK_*`, mettre les creds client id et client secret (à récupérer sur l'admin Keycloak) et redémarer la webapp.

![Screenshot from 2023-03-06 10-02-42](https://user-images.githubusercontent.com/7529/223064478-b7532d7c-bb9e-4c91-939e-f6571312f073.png)

Dans l'admin keycloak, Realms settings, mettre un display name, sélectionner le login theme ditp

![Screenshot from 2023-03-06 10-03-51](https://user-images.githubusercontent.com/7529/223065892-820aa4a4-7b99-44e9-8ccc-d31a9363764f.png)

Dans Login, activer "Forgot password" et "Remember me".

![Screenshot from 2023-03-06 10-11-17](https://user-images.githubusercontent.com/7529/223066272-588359db-4b67-45f0-aec2-b85aacaf1378.png)

Dans l'onglet Localization, ajouter la locale 'français' et la sélectionner comme locale par défaut :

![image](https://user-images.githubusercontent.com/7529/224278569-318752dc-2e8c-4b61-9af9-8c16adfbb3df.png)

Dans Authentication, dans les policies, choisir les contraintes sur les mots de passe par exemple (non recommandé ?)

![Screenshot from 2023-03-06 10-14-58](https://user-images.githubusercontent.com/7529/223067126-4e402fd1-b3e6-4ea0-b9f9-9beacf48ce7d.png)

## Gestion du thème

Le thème est customizable et se trouve dans le répertoire [/auth/themes/ditp/login](/DITP-pilotage/pilote-2/blob/main/auth/themes/ditp/login). 

La référence suivie pour construire ce thème est le thème de base de keycloak à la date de l'installation :
- https://github.com/genny-project/keycloak-themes/tree/c205857/themes/base/login

Tous les fichiers templates n'ont pas été utilisés car nous n'utilisons pas toutes les pages et composants disponibles.

## Gestion du nom de domaine

### Changements à faire

Les liens cibles pour la Webapp et Keycloak étant :

- TARGET_WEBAPP_URL=https://pilote.modernisation.gouv.fr
- TARGET_KEYCLOAK_URL=https://auth.pilote.modernisation.gouv.fr

#### Côté configuration Webapp

Variables d'environnement à changer :

- NEXTAUTH_URL=$TARGET_WEBAPP_URL
- KEYCLOAK_ISSUER=$TARGET_KEYCLOAK_URL/realms/DITP

#### Côté configuration Keycloak

Variables d'environnement à changer :

- KC_HOSTNAME_URL=$TARGET_KEYCLOAK_URL
- KC_HOSTNAME_ADMIN_URL=<URL de l'app keycloak Scalingo>

Dans la conf du client `pilote` du realm `DITP`, dans la section Settings > Access settings :

- Valid redirect URIs -> `$TARGET_WEBAPP_URL/api/auth/*`
- Valid post logout redirect URIs -> `$TARGET_WEBAPP_URL/api/auth/*`
- Web origins -> `$TARGET_WEBAPP_URL`

### Certificats

Scalingo va essayer de générer des certificats letsencrypt, mais nous n'en avons pas besoin. Dans le dashboard Scalingo, sur l'application cible, dans l'onglet Settings, section Domain / SSL, ajouter le nom de domain s'il n'est pas déjà configuré, puis, si une erreur letsencrypt apparaît, cliquer sur le petit crayon rouge et uploader le certificat et la clé.

#### Pas à pas

- On a généré une clé privée et une demande de certification :

```bash
$ openssl genrsa 2048 > request.key
$ openssl req -new -key request.key > request.csr
```

La demande a été transmise à Certigna.

En retour, Certigna nous a transmis un fichier de dcv, que nous avons installé sur l'application temporairement par variable d'env et procfile (en mode ultra KISS) :

```
web: bash -c 'mkdir -p tmp/.well-known/pki-validation ; echo -n $DCV_CONTENT > tmp/.well-known/pki-validation/$DCV_FILENAME ; cd tmp ; python3 -m http.server'
```

- https://www.certigna.com/faq/certigna-ssl/
- https://www.certigna.com/presentation-des-methodes-de-validation-de-controle-de-domaine-dcv/

Une fois les domaines validés, Certigna nous a transmis des certificats au format PEM, que nous avons uploadé dans Scalingo avec le .key généré précédemment.

- https://doc.scalingo.com/platform/app/ssl#generate-your-own-certificate-manually

Ce n'est pas fini, on a eu le souci ci-dessous.

#### Pb avec Next-auth

Les certificats fournis fonctionnaient bien avec le navigateur, mais le code de next-auth n'arrivait pas à effectuer des requêtes sur https://auth.pilote.modernisation.gouv.fr

C'était dû au fait que les certificats qu'on a récupérés ne contenaient pas les certificats intermédiaires. Le navigateur est capable de faire le job, mais une requête HTTP par Node.js échoue. Ce problème est remonté par Node.js, mais c'est un problème de conf des certificats, qu'il faut corriger en complétant les certificats et en les uploadants complets sur Scalingo.

Pour reproduire le pb / la correction, tester avec la commande ci-dessous qui ne doit pas renvoyer d'erreur :

```bash
$ node -e "fetch('https://pilote.modernisation.gouv.fr')"
```

Si la commande ci-dessus remonte une erreur `Error: unable to verify the first certificate` ou `UNABLE_TO_VERIFY_LEAF_SIGNATURE`, c'est probablement que le certificat fourni ne contient pas le certificat intermédiaire. Ce sont des erreurs qu'on voyait dans les logs de l'application quand les certificats incomplets étaient configurés dans Scalingo.

La correction qui a fonctionné était d'analyser le certficat fourni :

```bash
$ openssl x509 -in pilote.pem -text
```

Dans la sortie texte, on voit qu'il n'y a qu'un certificat et pas une chaîne complète, et on trouve la ligne :
```
CA Issuers - URI:http://autorite.dhimyotis.com/servicesca.der
```

On peut télécharger ce `.der` public et le convertir en `.pem` :

```bash
$ openssl x509 -inform der -in servicesca.der -out servicesca.pem
```

Ensuite joindre son contenu à la suite du certificat initial :

```bash
$ cat pilote.pem servicesca.pem > pilote_full.pem
```

Pour finir on réupload le certificat complet (`pilote_full.pem`) avec le `.key` dans l'interface Scalingo comme vu ci-dessus.

## Configuration de l'addon Scalingo OpenVPN

On a suivi la conf normale, avec quatre fichiers pour la conf, le cert, la clé, et le ca, plus les champs user et password. Mais on tombait sur l'erreur `Options error: You must define CA file (--ca) or CA path (--capath)`, concluant par `! Fail to start OpenVPN daemon` alors qu'on avait bien la variable `SCALINGO_OPENVPN_CA` avec la bonne valeur suite à notre configuration de l'addon.

On a aussi essayé d'ajouter un élément <ca> avec le contenu du fichier .ca dans le contenu du fichier `.ovpn` (champs `OpenVPN config file` de la conf Scalingo). On n'a pas de message comme quoi ça réussit, comme `-----> OpenVPN connected` :shrug: 

## Références

- Guide to deploy Keycloak on Scalingo (voir point d'attention ci-dessus) ~ https://scalingo.com/blog/guide-to-deploy-keycloak-on-scalingo
- Deploying multiple apps from a mono repository on Scalingo ~ https://scalingo.com/blog/monorepo
- Scalingo OpenVPN ~ https://doc.scalingo.com/addons/scalingo-openvpn/start