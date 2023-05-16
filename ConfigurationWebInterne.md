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

Pour la db, se connecter à mysql et exécuter les lignes suivantes: [init.sql] (https://github.com/BilelBouquoyoue/Admin_2023/wiki/Fichier-sql)

* Code PHP et HTML dans le dossier /var/www/
Dans mon Dockerfile du dossier web j'exécute les commandes suivantes pour copier les fichiers au bon emplacement.

    COPY ./index.php /var/www/html/
    COPY ./www-woodytoys-lab.conf /etc/apache2/sites-available/
    COPY ./apache2.conf /etc/apache2/
Le fichier [index.php](https://github.com/BilelBouquoyoue/Admin_2023/wiki/Index.php) est copié dans /var/www/html 

## Sources:
(https://www.cloudways.com/blog/connect-mysql-with-php/#databaseconnection)
(https://doc.ubuntu-fr.org/apache2)
