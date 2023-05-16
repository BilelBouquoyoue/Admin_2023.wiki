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

## Installation d'Apache2 + modules
Dans le Dockerfile, installer les modules suivants:

    RUN apt-get update && apt-get upgrade -y
    RUN apt-get install apache2 php php-cli php-mysql libapache2-mod-php -y

## Configuration des sites www et b2b
Dans mon Dockerfile du dossier web j'exécute les commandes suivantes pour copier les fichiers au bon emplacement.

    COPY ./index.html /var/www/html/www/
    COPY ./b2b.php /var/www/html/b2b/
    COPY ./www-m1-5-ephec-ti-be.conf /etc/apache2/sites-available/
    COPY ./b2b-m1-5-ephec-ti-be.conf /etc/apache2/sites-available/

Indiquer à apache quels sites sont à utiliser

    RUN a2ensite www-m1-5-ephec-ti-be.conf && a2ensite b2b-m1-5-ephec-ti-be.conf

Afin de pouvoir accéder aux sites en https sur le port 443, activer ssl

    RUN a2enmod ssl

## Configuration d'apache
Dans mon Dockerfile, ajouter la ligne:

   COPY ./apache2.conf /etc/apache2/