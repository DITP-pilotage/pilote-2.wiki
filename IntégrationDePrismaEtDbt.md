# Incompatibilité entre la génération des tables par dbt et la création des tables par prisma

## Problématique :
dbt et Prisma ne peuvent pas communiquer simplement. Le renommage n'est pas possible opérable. De plus, les champs écrit par dbt sont tous nullables alors que ceci sont parfois non nullabes sur Prisma. Cela crée un delta entre le schéma maintenu par prisma et celui écrit par dbt, bloquant ainsi prisma dans l'exécution des migrations.

### Solution pour aujourd'hui : 
Pas de renommage de colonnes, juste de l'ajout et, quand tout est refacto, un décomissionnement de l'ancienne colonne.
Voici donc les bonnes pratiques à suivre dorénavant : 
- Pour le renommage de colonne, ou le changement de type d'une colonne : il faudra créer 3 tâches à réaliser en série.
    1. Côté Data, on ajoute une nouvelle colonne avec le bon nom et/ou le bon type.
    2. Une fois la tâche réalisée côté data, on réalise les modifications nécessaires dans la partie back et front pour se brancher à la nouvelle colonne.
    3. Enfin, la team data supprime la colonne.
- Procédure de tests quand on modifie ou importe des données : On joue les imports de données avec DBT. Puis on lance l'application en utilisant la BDD (`USE_DATABASE=true`). On va ensuite naviguer dans les pages de l'application, dans les pages chantiers, dans les détails de l'indicateur. 
A terme, cela serait optimal si c'est automatisé. L'objectif de ce test est de valider le lien entre le front et la partie data (par l'intermédiaire du back).

### Option 1 
Prisma détient le modèle et dbt insert les données dedans.
- Risque : les pipelines de données peuvent échouer si dbt n'est pas en phase avec Prisma.
- Solution à ce risque : on pourrait faire des tests qui permettent de gérer la désynchronisation entre dbt et Prisma.

### Option 2 
dbt crée la table et Prisma crée la vue. Un job transfert les données de la table vers la vue Prisma.
- Intérêt : il y a le code source et le schéma qui va avec qui fait que Prisma et dbt fonctionnent.

### Option 3 : investiguer comment d'autres entreprises ont fait pour corriger ce problème.
- Problème : c'est long.

### Option 4 : changer d'outil pour prisma

Crainte évoquée : lors de la reprise du projet, cela peut-être compliqué de comprendre l'intégration entre dbt et Prisma.

A date du 12/07/2023, la solution retenue est l'option 1. Il est donc nécessaire de vérifier qu'après chaque déploiement de l'application, les migrations prisma se soient bien passées avant de lancer le déploiement des datajobs (dbt).