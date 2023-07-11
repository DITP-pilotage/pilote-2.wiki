# Gestion des variables d’environnement data 

Afin de configurer vos environnements locaux et sur scalingo ([dev-datajobs-ditp](https://dashboard.scalingo.com/apps/osc-secnum-fr1/dev-datajobs-ditp) et [prod-datajobs-ditp](https://dashboard.scalingo.com/apps/osc-secnum-fr1/prod-datajobs-ditp)), il est nécessaire de comprendre les dépendances externes du projet : 
* La première dépendance est celle à PPG_metadata, qui permet de récupérer les données de configurations des chantiers et des projets structurants. Ces données servent donc de référentiel. ⚠️ Si un fichier est déplacé ou renommé, il sera donc nécessaire de mettre à jour les variables d'environnement sur l'ensemble des environnement. Voici les variables d'environnement
    * PPG_METADATA_DIRECTORY est le chemin vers le répertoire git PPG_metadata (là où vous avez git clone le projet).
    * PPG_METADATA_VIEWS est le chemin vers le dossier ´views´ dans PPG_metadata.
    * PPG_METADATA_MODELS est le chemin vers le dossier ´models´ dans PPG_metadata.
    * PPG_METADATA_CONFIG_CALCUL est le chemin vers le dossier ´config_calculs/[env]´ dans PPG_metadata. Ce dossier contient notamment le fichier de parametrage des indicateurs permettant de calculer leur valeurs actuelles et taux d’avancement. Le dossier ´[env]´ permet de sélectionner au choix le fichier de test ou le fichier en production.
    * PPG_METADATA_GITHUB_TOKEN est une variable **specifique** aux env de dev et de prod

* La seconde dépendance est sur les données de Dfakto, qui regroupe les données d'avancement des chantiers et des projets structurants.
    * DUMP_DFAKTO_TEMP est le dossier où l’on souhaite télécharger les fichiers lors d’un import des chantiers et projets structurants de Dfakto.
    * SSH_KEY_INGEST_DATA_DFAKTO
    * URL_INGEST_DFAKTO
    * USER_INGEST_CHANTIER_DFAKTO
    * USER_INGEST_PROJET_DFAKTO

* La troisième dépendance concerne la Base de Données dans laquelle on écrit les données des sources, on transforme ces données en taux d'avancement et on les expose à l'application Pilote 2. Ces variables suivent les recommandations de nommage de PostgreSQL
    * PGHOST 
    * PGPORT 
    * PGUSER 
    * PGPASSWORD 
    * PGDATABASE 
    * DATABASE_URL est un peu spécifique, c'est concaténation des éléments ci-dessus sous la forme postgresql://[PGUSER[:PGPASSWORD]@][PGHOST][:PGPORT][/PGDATABASE][?param1=value1&...]

* Par ailleurs, pour le bon fonctionnement du projets d'autres variables sont nécessaires : 
    * ENVIRONMENT
    * IMPORT_COMMENTAIRES
    * INPUT_DATA_INDICATEURS
    * SCALINGO_LOGS_URL
    * TCHAP_BASE_URL
    * TCHAP_ROOM_ID
    * TCHAP_ACCESS_TOKEN
    * SHOULD_RUN_DATA_JOBS
    * PROJECT_DIR
