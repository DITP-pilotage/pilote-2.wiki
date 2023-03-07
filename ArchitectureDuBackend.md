À date (2022-12-23), les répertoires du backend sont structurés comme suit :

```bash
src/server
├── domain
│   ├── chantier
│   │   ├── Chantier.interface.ts
│   │   ├── ChantierAvancement.interface.ts
│   │   ├── ChantierInfo.interface.ts
│   │   ├── ChantierInfoRepository.interface.ts
│   │   ├── ChantierRepository.interface.ts
│   │   └── Météo.interface.ts
│   ├── indicateur
│   │   ├── Indicateur.interface.ts
│   │   └── Type.interface.ts
│   └── périmètreMinistériel
│       ├── PérimètreMinistériel.interface.ts
│       └── PérimètreMinistérielRepository.interface.ts
└── infrastructure
    ├── Dependencies.ts
    ├── chantier
    │   ├── ChantierInfoRandomRepository.ts
    │   ├── ChantierInfoSQLRepository.integration.test.ts
    │   ├── ChantierInfoSQLRepository.ts
    │   ├── ChantierRandomRepository.ts
    │   ├── ChantierRandomRepository.unit.test.ts
    │   ├── ChantierSQLRepository.integration.test.ts
    │   └── ChantierSQLRepository.ts
    ├── périmètreMinistériel
    │   ├── PérimètreMinistérielRandomRepository.ts
    │   ├── PérimètreMinistérielSQLRepository.integration.test.ts
    │   └── PérimètreMinistérielSQLRepository.ts
    └── test
        └── integrationTestSetup.ts
```

### Principes

L'idée principale est la séparation forte entre les classes de l'infrastructure et les classes du domaine, et le sens des dépendances : une classe du répertoire domain ne doit pas dépendre d'une classe de l'infrastructure.

Pour savoir si la dépendance entre une classe domain et une classe infra est dans le bon sens, on peut se poser la question : "est-ce qu'un changement dans la classe infrastructure peut casser la compilation de la classe domain ?" La réponse à cette question doit être non.

Le code frontend utilise du code backend, mais il n'utilise que des objets du répertoires domain, à l'exception du fichier `src/server/infrastructure/Dependencies.ts`. Ce fichier `Dependencies.ts` est en charge d'instancier et de rendre accessibles des objets implémentant les interfaces définies dans le domaine, comme les repositories.

### Conséquences

Le bénéfice de ce fonctionnement est que les repositories utilisés par le frontend sont interchangeables : on peut démarrer l'application avec des repositories générant des valeurs en mémoire (utile pour le développement), ou avec des repositories s'appuyant sur une vraie base de données.

Ce fonctionnement permet également de cantonner toutes les références à des frameworks externes comme Prisma au répertoire infrastructure. En dehors du répertoire d'infrastructure, le code ne doit pas avoir connaissance de Prisma ni des objets gérés par Prisma. 

L'inconvénient de ce fonctionnement est d'ajouter du code car il oblige à spécifier explicitement une interface pour les repositories.

### Point de détail

Afin de cantonner les objets Prisma à l'intérieur du répertoire infrastructure, les méthodes de répositories ne renvoient pas les objets prisma directement, mais un objet métier construit à partir des résultats renvoyés par les requêtes Prisma.

Voir par exemple la méthode `mapToDomain()` dans la fonction ci-dessous, qui trouve un chantier par son id dans la base de données et qui le renvoit :

```typescript
  async getById(id: string) {
    const chantierPrisma = await this.prisma.chantier.findUnique({
      where: { id },
    });
    if (!chantierPrisma) {
      throw new Error(`Erreur: Chantier '${id}' non trouvé.`);
    }
    return mapToDomain(chantierPrisma);
  }
```

Dans cet exemple, la fonction `mapToDomain()` a la responsabilité de construire un objet métier à partir de l'objet Prisma.

## Pour aller plus loin

Pour aller plus loin, on pourrait ajouter une couche de service applicative entre les repository et les appels Web (appels Web à ce jour = `getServerSideProps` et `fetch`). Cette couche applicative serait utile pour ranger l'orchestration des repositories quand elle devient compliquée. Quand l'application exposera des écritures, cette couche applicative pourra aussi matérialiser la notion de transaction métier, et exposer des transactions métier à la couche présentation.

Cette couche de service applicative associée à la couche infrastructure matérialiserait alors une architecture hexagonale, ou un premier pas vers une clean architecture.

Conséquences :
- les échange entre backend et frontend seraient plus facilement identifiables
- les lectures complexes et les (futures) transactions métier seraient mieux encapsulées et découplées de la logique de présentation
- les lectures simples seraient complexifiées par une couche service applicative passe-plat