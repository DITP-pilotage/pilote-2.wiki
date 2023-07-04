WIP

Afin de configurer vos environnements locaux et sur scalingo ([dev-datajobs-ditp](https://dashboard.scalingo.com/apps/osc-secnum-fr1/dev-datajobs-ditp) et [prod-datajobs-ditp](https://dashboard.scalingo.com/apps/osc-secnum-fr1/prod-datajobs-ditp)), il est nécessaire de comprendre les dépendances externes du projet : 
* La première dépendance est celle à PPG_metadata, qui permet de récupérer les données de configurations des chantiers et des projets structurants. Ces données servent donc de référentiel. ⚠️ Si un fichier est déplacé ou renommé, il sera donc nécessaire de mettre à jour les variables d'environnement sur l'ensemble des environnement. Voici les variables d'environnement
    * aaa
* La seconde dépendance est sur les données de Dfakto, qui regroupe les données d'avancement des chantiers et des projets structurants.
    * DUMP_DFAKTO_TEMP est le dossier où l’on souhaite télécharger les fichiers 
    * DUMP_DFAKTO_PS=<absolute_path_to_pilote-2>/data_management/input_data/private_data/dump_dfakto_octo_ps
    * PPG_METADATA_DIRECTORY=<absolute_path_to_pilote-2>/data_management/input_data/private_data/PPG_metadata/
    * PPG_METADATA_VIEWS=<absolute_path_to_pilote-2>/data_management/input_data/private_data/PPG_metadata/views
    * PPG_METADATA_MODELS=<absolute_path_to_pilote-2>/data_management/input_data/private_data/PPG_metadata/models
    * IMPORT_COMMENTAIRES=<absolute_path_to_pilote-2>/data_management/input_data/private_data/import/commentaires
    * INPUT_DATA_INDICATEURS=<absolute_path_to_pilote-2>/data_management/input_data/private_data/import/indicateurs
    * PPG_METADATA_CONFIG_CALCUL=<absolute_path_to_pilote-2>/data_management/input_data/private_data/PPG_metadata/config_calculs/sample-1

* La troisième dépendance concerne la Base de Données dans lesquels on écrit les données des sources, on transforme ces données en taux d'avancement et on les expose à l'application Pilote 2.
    * AAAAAA