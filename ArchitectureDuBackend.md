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