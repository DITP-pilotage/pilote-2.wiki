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
* Le code est en français au maximum. Seul le nom de certains termes techniques et standards liés aux librairies utilisées restent en anglais.  
`Exemple: get, set, use... restent en anglais`
* Le code doit être autoportant via le nommage des variables et des fonctions et doit être complété par les tests.
* La présence de commentaire dans le code, bien que pas strictement interdite, est un bad smell et doit lever une alerte lors de la revue de code. 
* La pratique du TDD n'est pas obligatoire, cependant il est fortement conseillé lors du pair ou du mob programming.
* Pour générer des jeux de données aléatoires, on utilise des fixtures, voir le répertoire `src/fixtures`. Un autre pattern possible est le pattern Builder, comme montré dans cet exemple : <https://gitlab.com/mickaelw/demo-clean-architecture-frontend/-/blob/Part1/src/app/pokemon/usecases/pokemon.builder.ts>
- Un article intéressant sur les migrations Prisma : <https://www.prisma.io/docs/guides/database/production-troubleshooting>

## Mises à jour des versions NPM

Voir [[MisesAJourDesPaquetsNPM]].

## Checklist de diagnostic d'un soucis sur l'application

La liste ci-dessous n'est pas exhaustive ni prescriptive. Suivez ce qui semble 
- Observer le problème sur l'application
- Aller sur le dashboard Scalingo
    - Regarder le status et les logs du déploiement le plus récent, et / ou des déploiements précédents
        - est-ce que les logscomparer avec un déploiement antérieur dont on pense qu'il s'est bien passé
