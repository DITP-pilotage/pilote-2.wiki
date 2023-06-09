# Objectif de cette page
Lors du démarrage du projet nous avons établi une liste de standards et de pratiques que nous aimerions adopter.  
Conscients que ces pratiques évoluent au fur et à mesure du projet, l'objectif de cette page est donc de les référencer de manière exhaustive et le plus à jour possible.

## Architecture du Backend

Voir [[ArchitectureDuBackend]].

## Git
* Création d'une nouvelle branche depuis la branche main pour chaque nouveau ticket (format: numéroDeTicket-descriptif-bref).  
`Exemple: 7-créer-le-pied-de-page`
* Utilisation du standard [conventional commit](https://www.conventionalcommits.org/en/v1.0.0/), avec pour spécificité de devoir indiquer, entre parenthèses, le numéro du ticket associé à la fin du nom de commit.  
`Exemple: feat: ajoute un pied de page sur toutes les pages (7)`
* Utilisation des [commits atomiques](https://en.wikipedia.org/wiki/Atomic_commit).    
* Lorsqu'un ticket est terminé, création d'une Pull Request sur Github afin que le code puisse être revu par un/une autre développeur.
* La première personne disponible effectue la revue de manière asynchrone (ou synchrone si besoin) et en indiquant les retours via l'interface Github. 
* N'importe quelle personne de l'équipe peut faire une revue. En cas de doute il est toujours possible de contacter d'autres membres de l'équipe.
* Lors de la revue le code est revu mais la fonctionnalité est également testé sur l'ordinateur du/de la reviewer.
* Seuls les tickets développés en MOB n'ont pas besoin de revue.
* En cas de retours sur la Pull Request, le développeur qui a assuré le développement effectue les corrections puis peut à nouveau, dans le cas où les changements sont importants, soumettre les changements à une nouvelle revue.
* Lorsque la pull request est validée, celle-ci peut être mergé. 
  * Les commits atomiques ne sont pas squashés. 
  * L'ensemble des commits de la branche doit être rebasé sur la branche main.
  * Utilisation d'un commit de merge qui suit également la convention de nommage décrite plus haut. **Le mot merge ne doit pas apparaitre dans le nom du commit**.
  * Pas de fast forward

## Code

* Nous avons mis en place des linters standards et assez stricts afin de garantir au maximum l'homogénéité du code et le respect de bonnes pratiques
* Les interfaces et types Typescript sont dans des fichiers se terminant par .interface.ts
* Les [[TestsUnitaires]] sont dans des fichiers se terminant par .unit.test.ts
* Les tests d'intégration sont dans des fichiers se terminant par .integration.test.ts
* Les fichiers de style CSS sont dans des fichiers se terminant par .module.scss
* Les fichiers sont colocalisés et identifiés via leurs extensions   
`Exemple: footer.ts, footer.interface.ts, footer.unit.test.ts sont tous dans le même dossier`
* Le code est en français au maximum. Seul le nom de certains termes techniques et standards liés aux librairies utilisées restent en anglais.  On utilise aussi le terme `récupérerXXX` dans le code qu'on écrit, qui est aussi parlant.   
`Exemple: get, set, use... restent en anglais`
* Le code doit être autoportant via le nommage des variables et des fonctions et doit être complété par les tests.
* La présence de commentaire dans le code, bien que pas strictement interdite, est un bad smell et doit lever une alerte lors de la revue de code. 
* La pratique du TDD n'est pas obligatoire, cependant il est fortement conseillé lors du pair ou du mob programming.

- Un article intéressant sur les migrations Prisma : <https://www.prisma.io/docs/guides/database/production-troubleshooting>

## Mises à jour des versions NPM

Voir [[MisesAJourDesPaquetsNPM]].

## Génération de jeux de données

- On a trois besoins un peu différents pour générer des données de test :
    - générer des objets applicatifs pour les tests front automatisés, aujourd'hui les fixtures sont utilisées pour ça : voir le répertoire `src/fixtures`
    - générer des objets applicatifs pour les afficher dans la Webapp pendant le développement, aujourd'hui les fixtures sont aussi utilisées pour ça, cette solution a l'avantage de ne pas nécessiter de base de donnée pour le développement front
    - générer des données pour insérer des lignes en base de données pour les tests d'intégration BDD de la Webapp, aujourd'hui les builders sont utilisés pour ça, voir le répertoire `src/server/infrastructure/test/rowBuilder`.
        - Le modèle suivi est celui-ci : <https://gitlab.com/mickaelw/demo-clean-architecture-frontend/-/blob/Part1/src/app/pokemon/usecases/pokemon.builder.ts>
        - Une bonne référence pour le pattern builder est le livre "Effective Java, 3rd Edition", Item 2: Consider a builder when faced with many constructor parameters.
- Le besoin d'afficher des données dans la Web app pendant le développement pourrait aussi être résolu par une autre solution, qui est en cours d'évaluation. On pourrait insérer des seeds anonymisées et versionnées avec le code pour pouvoir développer l'application avec une base de donnée locale remplie. Le plus proche de cette solution dans ce qu'on a déjà est la possibilité de générer des données sous forme de lignes à insérer en base.
    - Prisma propose un mécanisme de seed qui utilise plutôt des lignes de base de données que des objets applicatifs : <https://www.prisma.io/docs/guides/database/seed-database>

Notes :
- Les objets applicatifs sont légèrement différents dans leur structure des objets représentants les lignes de bases de données, donc on ne peut pas forcément utiliser les mêmes builders / fixtures pour les deux
- Comme l'application Web ne fait que des lectures sur la base, on n'a pas de méthode d'insertion de données applicatives à ce jour

## Workflow data -> application

Voir :

- [[IntégrationDePrismaEtDbt]]

## Checklist de Mise En Production

Voir : [[ChecklistDeMiseEnProd]]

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

## Connexion aux données de Scalingo

Il peut être nécessaire de lancer une application Web locale sur la base de donnée de Scalingo.

Le principe est d'ouvrir un tunnel ssh local vers la base Scalingo, et de configurer son application Web locale pour se connecter sur le tunnel.

### Note importante

Pour l'instant l'application Web n'effectue aucune écriture en base. Si l'application Web commence à faire des écriture en base, il faudra faire très attention quand on connecte une Web app locale sur la base de prod, de ne pas changer des valeurs "pour tester", ou de bien savoir qu'on est en train de modifier les données côté Scalingo.

### Prérequis

- Avoir un compte Scalingo, et avoir accès à l'application pilote-ppg sur son compte Scalingo.
- Avoir installé le cli `scalingo` : https://doc.scalingo.com/platform/cli/start
- Avoir mis une clé publique sur son compte Scalingo : https://dashboard.scalingo.com/account/keys
- Avoir sa clé chargé dans son agent ssh (`ssh-add -l` pour lister les clés chargées, `ssh-add` pour charger la clé)
    - si besoin, demander de l'aide ou voir les sections sur ssh ici : https://doc.scalingo.com/platform/getting-started

### Ouvrir le tunnel ssh vers la base Scalingo

La commande à exécuter pour ouvrir le tunnel ssh est :

```bash
scalingo -a pilote-ppg db-tunnel SCALINGO_POSTGRESQL_URL
```

Quand on l'exécute, cette commande nous indique que le tunnel est ouvert, sur `127.0.0.1:10000`.

On peut retrouver cette commande sur le dashboard Scalingo de l'application pilote-ppg. Aller sur la page de gestion de l'addon Postgres. C'est le lien "Dashboard" de la ligne "PostgreSQL" dans l'encadré "Addons" à droite de cette page :
- https://dashboard.scalingo.com/apps/osc-fr1/pilote-ppg/


### Configurer son application pour se connecter par le tunnel

Pour que l'application utilise la base de donnée Scalingo à travers le tunnel ssh, il faut d'abord éditer la variable d'environnement `DATABASE_URL` dans le fichier non versionné `.env`.

Suite à l'opération ci-dessus, le host est `127.0.0.1`, et le port est `10000`, donc l'url aura la forme : `postgres://user:password@127.0.0.1:10000/base`.

Pour trouver la valeur de `user`, `password`, et `base`, regarder la variable d'environnement de l'application Scalingo ici :

- https://dashboard.scalingo.com/apps/osc-fr1/pilote-ppg/environment

### Lancer son application locale en activant la base de donnée

```
USE_DATABASE=true npm run dev
```


