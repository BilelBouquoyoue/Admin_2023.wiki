# Configuration du service interne Web

## Etat du fonctionnement
* Configuration DNS
* Installation d'Apache2 et des modules nécessaires
* Configuration d'Apache2
* Création d'un conteneur docker pour héberger le serveur Web
* Le site www est disponible via http

## Configuration DNS
Dans le fichier m1-5.ephec-ti.be.zone, ajouter la ligne suivante: 
    www          IN     A       45.76.43.233

* Installation d'Apache2 + modules
Dans le Dockerfile, installer les modules suivants:

    RUN apt-get update && apt-get upgrade -y
    RUN apt-get install apache2 php php-cli php-mysql libapache2-mod-php -y

Pour la db, se connecter à mysql et exécuter les lignes suivantes:[init.sql](https://github.com/BilelBouquoyoue/Admin_2023/wiki/Fichier-sql)

* Code PHP et HTML dans le dossier /var/www/
Dans mon Dockerfile du dossier web j'exécute les commandes suivantes pour copier les fichiers au bon emplacement.

    COPY ./index.php /var/www/html/
    COPY ./www-woodytoys-lab.conf /etc/apache2/sites-available/
    COPY ./apache2.conf /etc/apache2/
Le fichier [index.php](https://github.com/BilelBouquoyoue/Admin_2023/wiki/Index.php) est copié dans /var/www/html 

## Sources:
(https://www.cloudways.com/blog/connect-mysql-with-php/#databaseconnection)
(https://doc.ubuntu-fr.org/apache2)
