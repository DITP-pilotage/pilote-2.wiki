La commande `npm outdated` permet de voir la version courante, la version demandée, et la dernière version disponible pour chaque librairie. Précéder la commande par `npm ci` pour être à jour des paquets demandés est une bonne idée.

On souhaite monter au moins les versions mineures et patch.

Avec VS Code on peut utiliser un plugin pour sélectionner la nouvelle version de chaque librairie. Avec IntelliJ / WebStorm aussi, avec bouton droit sur les libs dans le package.json.

Principe :

1. Mettre la nouvelle version dans le package.json
1. Faire npm install

Faire un commit de mise à jour de toutes les mineur et patch, et s'il y a des changement de version majeure, faire un commit à part. Pour les montées de version majeures, bien lire le changelog de chaque lib, identifier les breaking changes et les traiter dans le même commit que la montée de version correspondante. Pour des changements de version majeure compliqués, on peut les isoler chacune dans leur commit.

Note : `npm update` est déconseillé car il ne met pas à jour le package.json.

Note : `npm audit` permet de détecter les vulnérabilités de nos dépendances.