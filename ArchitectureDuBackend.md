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

L'idée principale est la séparation forte entre les classes de l'infrastructure et les classes du domaine, et le sens des dépendances : une classe du répertoire domain ne doit pas dépendre d'une classe de l'infrastructure.

Pour savoir si les dépendances entre une classe domain et une classe infra sont dans le bon sens, on peut se poser la question : "est-ce qu'un changement dans la classe infrastructure peut casser la compilation de la classe domain ?" La réponse à cette question doit être non.

Le code frontend utilise du code backend, mais il n'utilise que des objets du répertoires domain, à l'exception du fichier `src/server/infrastructure/Dependencies.ts`. Ce fichier `Dependencies.ts` est en charge d'instancier et de rendre accessibles des objets implémentant les interfaces définies dans le domaine.