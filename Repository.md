Le pattern Repository est une façon d'abstraire la couche de persistence d'une application.

Une façon de voir le pattern Repository est de considérer qu'il représente une collection qui permet d'accéder à tous les objets d'un type donné. Par exemple nous avons commencé par implémenter un repository de chantiers pour accéder à la liste des chantiers.

L'interface (les fonctions publiques) du repository est définie en terme métiers. Les notions de SQL et d'ORM ne doivent pas apparaître dans les signatures (types des arguments, type de retour) de ces fonctions publiques.

### Références

Un article qui donne plusieurs façons d'implémenter des repositories :

- https://lostechies.com/jimmybogard/2009/09/03/ddd-repository-implementation-patterns/