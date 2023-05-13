# Arborescence des fichiers

mail/

    ├── dovecot.conf

    ├── Dockerfile

    └── main.cf

# Maintenance

#Troubleshooting
* Mise à jour 
    apt-get update && upgrade
    apt-get install postfix
    apt-get install dovecot


* Vérification du service
     apt-get install systemctl
    systemctl status dovecot
    systemctl status postfix

* Si le service est sur un conteneur docker, vérifiez si le conteneur tourne correctement: 
    docker ps -a

* Vérifier si les fichiers sont à la bonne place, si le nom de domaine est enregistré dans le SOA. 
