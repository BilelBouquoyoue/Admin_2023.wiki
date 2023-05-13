# Arborescence des fichiers
database/

        ├── init.sql

        ├── Dockerfile

web/

     ├── apache.conf

     ├── Dockerfile

     ├── index.php

     └── www-woodytoys-lab.conf


Dans le fichier apache2.conf 

    <Directory />
            Options FollowSymLinks
            AllowOverride None
            Require all denied
    </Directory>

    <Directory /usr/share>
            AllowOverride None
            Require all granted
    </Directory>

    <Directory /var/www/>
            Options Indexes FollowSymLinks
            AllowOverride None
           Require all granted
    </Directory>

www-woodytoys-lab.conf

    <VirtualHost *:80>
            ServerAdmin webmaster@woodytoys.lab
	    ServerName www.woodytoys.lab
            DocumentRoot /var/www/html
            DirectoryIndex index.php

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>

index.php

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
				echo "<tr><td>" . $row["ID"]. "</td><td>" . $row["Nom"]. "</td><td> " . $row["Description"]. "</td><td> " . $row["Prix"].  " €</td></tr>";
			}
			echo "</table>";
		} else {
			echo "Jeux indisponibles";
		}

		$conn->close();
		?>

	</body>
</html>



# Maintenance

### Mise à jour d'Apache2
1. Déplacer vous dans le dossier /etc/apache2/ et modifier le fichier apache2.conf
cd /etc/apache2.conf
nano apaache2.conf

2.Mettre à jour le conteneur et redémarrer le service apache2
sudo apt update && apt upgrade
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

