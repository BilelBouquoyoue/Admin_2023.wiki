# Configuration du service interne Web

##Etat du fonctionnement
* Installation d'Apache2 et du module PHP
* Configuration d'Apache2
* Installation de MariaDB
* Création d'un conteneur docker pour héberger le serveur Web
* Le site www est disponible via http

## Configuration
Dans le fichier woodytoys.lab.zone, ajouter la ligne suivante: 
    www          IN     A       10.10.2.3

* Installation d'Apache2 et Php
    sudo apt-get install apache2 
    sudo apt-get install php php-mysql libapache2-mod-php

* Installation de MariaDb
sudo apt-get install mariadb
mysql -u root -p

Pour la db, se connecter à mysql et le créer le fichier sql contenant les lignes suivantes:




