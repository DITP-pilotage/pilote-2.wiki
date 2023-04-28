# Où trouver les différentes documentations ?
Tout dépend du type de documentation que vous cherchez mais voici une liste vous permettant de vous y retrouver.

### Pratiques de travail et base de connaissances

> Sur ce wiki

- [[PratiquesDeDéveloppement]]
- [[IntégrationContinue]]
- [[TestsUnitaires]]
- [[Repository]]

### Installation et/ou configuration du projet

> Le/les fichiers README présents dans le projet.

- <https://github.com/DITP-pilotage/pilote-2/blob/main/README.md>
- <https://github.com/DITP-pilotage/pilote-2/blob/main/data/pilote_data_jobs/README.md>

### Checklist pour mise en production

- Choisir le commit à mettre en prod
- Vérifier l'état souhaité des nouvelles feature flip
- Vérifier que le commit à mettre en prod fonctionne en dev (passe fonctionnelle rapide)
- Est-ce l'ancien code va fonctionner avec les nouvelles données (migrations et import de données)
- Est-ce le nouveau code va fonctionner avec les anciennes données (migrations et import de données)
- Décider si on met les nouvelles données avant le nouveau code ou l'inverse ?
- Vérifier que la prod qu'on va remplacer est fonctionnelle avant de mettre en prod

### Historique de nos décisions d'architecture (ADR)

> Le dossier /doc/adr à la racine du projet.

- <https://github.com/DITP-pilotage/pilote-2/blob/main/doc/adr>

### Documentation métier

> Les tests dans l'application. Au besoin un commentaire dans le code peut être présent sur des règles métiers particulières.

### Documentation du code

> Via l'usage de Typescript et la façon de nommer les variables / fonctions. Au besoin un commentaire peut être présent sur les fonctions qui pourraient porter à confusion.