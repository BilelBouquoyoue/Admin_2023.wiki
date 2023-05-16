# Arborescence des fichiers
dmz/web/

     ├── apache2.conf

     ├── b2b-m1-5-ephec-ti-be.conf

     ├── b2b.php

     ├── Dockerfile

     ├── index.html

     └── www-m1-5-ephec-ti-be.conf


apache2.conf (directives ajoutées à la fin du fichier par défaut)

    Include sites-enabled/www-m1-5-ephec-ti-be.conf
    Include sites-enabled/b2b-m1-5-ephec-ti-be.conf

    ServerName m1-5.ephec-ti.be

b2b-m1-5-ephec-ti-be.conf

    <VirtualHost *:80>
        ServerAdmin webmaster@m1-5.ephec-ti.be
        ServerName b2b.m1-5.ephec-ti.be
        DocumentRoot /var/www/html/b2b/
        DirectoryIndex b2b.php

        Redirect permanent / https://b2b.m1-5.ephec-ti.be/

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

    <VirtualHost *:443>
        ServerAdmin webmaster@m1-5.ephec-ti.be
        ServerName b2b.m1-5.ephec-ti.be
        DocumentRoot /var/www/html/b2b/
        DirectoryIndex b2b.php

        SSLEngine on
        SSLCertificateFile "/etc/pki/b2b_cert/certificate.crt"
        SSLCertificateKeyFile "/etc/pki/b2b-m1-5-ephec-ti-be.key"
        SSLCertificateChainFile /etc/pki/b2b_cert/ca_bundle.crt
        SSLCipherSuite HIGH:!aNULL:!MD5

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

b2b.php

    <!DOCTYPE html>
    <html>
    <head>
    <style>
    table, th, td {
        border: 1px solid black;
    }
    </style>
    </head>
    <body>

    <?php
    $host = "10.10.3.2";
    $username = "root";
    $password = "super-secret-passwd";
    $dbname = "woodytoys";


    $conn = new mysqli($host, $username, $password, $dbname);

    if ($conn->connect_error) {
        die("Connection failed: " . $conn->connect_error);
    }

    $sql = "SELECT * FROM Jeux";
    $result = $conn->query($sql);

    if ($result->num_rows > 0) {
        echo "<table><tr><th>ID</th><th>Nom</th><th>Description</th><th>Prix</th></tr>";

        while($row = $result->fetch_assoc()) {
            echo "<tr><td>" . $row["ID"]. "</td><td>" . $row["Nom"]. "</td><td> " . 
    $row["Description"]. "</td><td> " . $row["Prix"].  " €</td></tr>";
        }
        echo "</table>";
    } else {
        echo "Jeux indisponibles";
    }

    $conn->close();
    ?>

    </body>
    </html>

Dockerfile

    FROM ubuntu:22.04

    ARG DEBIAN_FRONTEND=noninteractive

    RUN apt-get update && apt-get upgrade -y
    RUN apt-get install tzdata net-tools iproute2 iputils-ping dnsutils curl vim -y
    ENV TZ="Europe/Brussels"

    RUN apt-get install apache2 php php-cli php-mysql libapache2-mod-php -y

    COPY ./index.html /var/www/html/www/
    COPY ./b2b.php /var/www/html/b2b/
    COPY ./www-m1-5-ephec-ti-be.conf /etc/apache2/sites-available/
    COPY ./b2b-m1-5-ephec-ti-be.conf /etc/apache2/sites-available/

    COPY ./apache2.conf /etc/apache2/

    COPY ./www_cert/ /etc/pki/www_cert/
    COPY ./b2b_cert/ /etc/pki/b2b_cert/
    COPY ./www-m1-5-ephec-ti-be.key /etc/pki/
    COPY ./b2b-m1-5-ephec-ti-be.key /etc/pki/

    RUN a2enmod ssl
    RUN a2ensite www-m1-5-ephec-ti-be.conf && a2ensite b2b-m1-5-ephec-ti-be.conf

    CMD [ "apache2ctl", "-D", "FOREGROUND" ]

index.html

    <!DOCTYPE html>
    <html>
    <head>
    <style>
    h1 {
        color: red;
    }
    </style>
    </head>
    <body>
            <h1>Bienvenue chez Woodytoys</h1>
    </body>
    </html>

www-m1-5-ephec-ti-be.conf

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

# Maintenance

### Mise à jour d'Apache2
1. Déplacer vous dans le dossier /etc/apache2/ et modifier le fichier apache2.conf
cd /etc/apache2/
vi apaache2.conf
2. Mettre à jour le conteneur et redémarrer le service apache2
apt-get update && apt-get upgrade
service apache2 restart

### Mettre en place une base de donnée et l'insertion
mysql -u woodytoys -h localhost -p super-secret-passwd

* Procédure créer la table et l'insertion

fichier init.sql du dossier database contient 

CREATE TABLE Jeux (
    ID INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    Nom VARCHAR(100) NOT NULL,
    Description VARCHAR(500) NOT NULL,
    Prix float NOT NULL
);
INSERT INTO Jeux VALUES (NULL, 'Mikado', "Le mikado est un jeu d'adresse, praticable de 2 à 6 joueurs. Il se compose d'un ensemble de baguettes, longues d'environ 20 cm et effilées aux extrémités, que l'on laisse tomber de façon qu'elles s'enchevêtrent, avant de les retirer, une à une, sans faire bouger les autres", 25);
INSERT INTO Jeux VALUES (NULL, 'Jeu des petits cheveaux', 'Le jeu des petits chevaux ou jeu de dada est un jeu de société qui consiste à déplacer plusieurs pions (dits petits chevaux) par joueur (entre 1 et 4 par joueurs en général), et à les emmener sur la partie réservée à leur couleur. Le premier joueur qui arrive sur la dernière case remporte la partie', 15);
INSERT INTO Jeux VALUES (NULL, 'Virolon', 'Le virolon se joue grâce à un plateau rond et en légère cuve, une toupie et de six petites billes. Il y a douze trous sur le plateau, sur lesquels doivent s''arrêter les billes, éjectées du centre par le mouvement de la toupie.Un plateau de virolon. Chaque trou a une valeur indiquée, par exemple de 0 à 1 000 points.', 30);

# Troubleshooting
### Procédures et collecte d'information
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

* Il faut faire une vérification dans les logs qui se trouve dans le répertoire  cd var/log/apache2 .

On trouve dans ce répertoire les fichiers:

* access.log

* error.log

* other_vhosts_access.log

Procédure de test 1 : Taper la commande:  docker exec -it web_public /bin/bash pour se connecter sur le container du Web. Si résultat Error response from daemon: Container 01faaa3dc83895bcbc475d47c9f8a1fdcd086390d0f334deb4d5954d6bf61da2 is not running : Le problème vient du container qui n'est pas actif, sinon, le problème ailleurs.

Procédure de test 2 : Taper la commande: ping www.m1-5.ephec-ti.be pour tester si on arrive à joindre le service et le faire aussi avec le deuxième nom. Si le résultat de la requête ping n’a pas pu trouver l’hôte www.m1-5.ephec-ti.be, vérifiez le nom et essayez à nouveau. S'il s'affiche dans le terminal c'est qu'il n'arrive pas à trouver le nom du hôte; le problème vient des fichiers de configuration, sinon le problème est ailleurs.

# Erreurs fréquentes
* Les fichiers de configuration des pages ne sont pas configurés correctement. => La page requise n'apparaît pas.
* Oublier de préciser le dossier dans lequel sont situés les fichiers HTML ou PHP d'un site particulier => affiche la page par défaut qui n'est pas celle que souhaitez.
