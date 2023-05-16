# Configuration du service interne Web

## Etat du fonctionnement
* Configuration DNS
* Installation d'Apache2 et des modules nécessaires
* Configuration d'Apache2
* Configuration https
* Création d'un conteneur docker

## Configuration DNS
Dans le fichier m1-5.ephec-ti.be.zone, ajouter les lignes suivantes pour traduire les machines "www" et "b2b" par l'ip indiquée: 

    www          IN     A       45.76.43.233
    b2b          IN     A       45.76.43.233

## Installation d'Apache2 + modules
Dans le Dockerfile, installer les modules suivants:

    RUN apt-get update && apt-get upgrade -y
    RUN apt-get install apache2 php php-cli php-mysql libapache2-mod-php -y

## Configuration des sites www et b2b

Créer des vhosts sur le port 80 et 443 pour chacun des sites, ici voici un exemple avec le site www:

    <VirtualHost *:80>
        ServerAdmin webmaster@m1-5.ephec-ti.be
        ServerName www.m1-5.ephec-ti.be
        DocumentRoot /var/www/html/www/
        DirectoryIndex index.html

        Redirect permanent / https://www.m1-5.ephec-ti.be/

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

    <VirtualHost *:443>
        ServerAdmin webmaster@m1-5.ephec-ti.be
        ServerName www.m1-5.ephec-ti.be
        DocumentRoot /var/www/html/www/
        DirectoryIndex index.html

        SSLEngine on
        SSLCertificateFile "/etc/pki/www_cert/certificate.crt"
        SSLCertificateKeyFile "/etc/pki/www-m1-5-ephec-ti-be.key"
        SSLCertificateChainFile /etc/pki/www_cert/ca_bundle.crt
        SSLCipherSuite HIGH:!aNULL:!MD5

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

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

Sur base du fichier apache2.conf par défaut, ajouter les directives suivantes:

    Include sites-enabled/www-m1-5-ephec-ti-be.conf
    Include sites-enabled/b2b-m1-5-ephec-ti-be.conf

    ServerName m1-5.ephec-ti.be

Dans mon Dockerfile, ajouter la ligne:

   COPY ./apache2.conf /etc/apache2/

## Configuration https

Pour faire une demande https, créer un CSR (Certificate Signing Request) et une clé privée:

    openssl req -newkey rsa:4096 -keyout <my_private_key>.key -out <my_csr>.csr

Demander au près d'une autorité ssl, par exemple ZeroSSL, de créer des certificats (clés publiques).

Lorsque l'on demande auprès d'une autorité un certificat ssl pour accéder à nos sites web en https, il faut prouver que notre nom de domaine nous appartient. Plusieurs solutions sont possibles, notemment la validation par un resource record de type CNAME dans le fichier de zone. Pour ce faire, il faut ajouter une chaine de caractères que l'autorité vous demande de pointer vers une chaine appartenant à une zone externe, comme par exemple:

    <string>.m1-5.ephec-ti.be.     3600    IN    CNAME    <string>.<zone_externe>.

Lorsque le nom de domaine est bien vérifié, télécharger les certificats.

Copier les clés privées et les certificats sur le conteneur à l'aide du Dockerfile.

Vérifier que les chemins spécifiés pour les clés et les certificats sont corrects dans les vhosts 443.

## Création d'un conteneur docker

Sur base du Dockerfile, créer l'image puis lancer un conteneur à partir de celle-ci:

    docker build -t <nom_image> .
    docker run -d -p 80:80 -p 443:443 <nom_image>