Suite au ticket Trello 570, une optimisation de l'export CSV a été réalisée. Quelques infos à ce sujet.

### Problème

Avant optimisation, le téléchargement CVS par une personne qui a accès à tous les chantiers et tous les territoires déclenchait un traitement qui prenait beaucoup trop de mémoire au serveur. Quand ça se produisait plusieurs fois de suite, la RAM du serveur était saturée, ce qui faisait redémarrer le serveur Pilote. En conséquence, l'app était indispo pendant quelques secondes pour tout le monde.

### Solution réalisée

Les PRs [#449][449] et [#455][455] font que les exports CSV des chantiers puis des indicateurs envoient maintenant leurs données par tranche de 5 chantiers (environ 750 lignes pour 5 chantiers). Ces nombres sont configurables par les variables d'environnement `EXPORT_CSV_CHANTIERS_CHUNK_SIZE` et `EXPORT_CSV_INDICATEURS_CHUNK_SIZE`.

[449]: https://github.com/DITP-pilotage/pilote-2/pull/449
[455]: https://github.com/DITP-pilotage/pilote-2/pull/455

### Pour aller plus loin

Si toujours un pb, on peut soit jouer sur ces variables pour consommer encore moins de mémoire (au pris de plus de consommation CPU et d'un téléchargement plus long), mais aussi augmenter la mémoire disponible en upgradant l'instance Scalingo, ou augmenter le nombre de serveurs pour répartir la charge.

Il convient de monitorer la charge au fur et à mesure que de plus en plus d’utilisateurs utilisent l’appli et la charge que cela représente pour le serveur ( Un téléchargement par un utilisateur DITP admin n’est pas identique en terme de charge à un directeur de chantier car il y a beaucoup moins de données).