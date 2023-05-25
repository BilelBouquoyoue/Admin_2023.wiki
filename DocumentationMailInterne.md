# Arborescence des fichiers

mail/

    ├── dovecot
        └── auth.conf
        └── dovecot.conf

    ├── amavis
        └── node_id
        └── content_filter

    ├── postfix
        └── certificate.crt
        └── main.cf
        └── master.cf

    ├── Dockerfile

    └── private.key

# Maintenance
## Ajouter un utilisateur
Pour ajouter un utilisateur à notre service de messagerie, il est nécessaire de le mentionner dans le fichier virtual qui se trouve dans l'arborescence "DMZ/mail/virtual". Pour ce faire, il faut saisir l'adresse e-mail de l'utilisateur concerné, laisser un espace, et entrer son nom.

Une fois cette étape terminée, il est également nécessaire d'ajouter la commande "RUN adduser nomutilisateur" dans le dockerfile associé au service de messagerie.

En outre, il est important de compléter la ligne "command bash: ..." dans le service de messagerie avec la phrase "&& chown nomutilisateur /var/mail/nomutilisateur". Cette ligne se trouve dans le fichier docker-compose interne.yml, qui est situé à la racine du projet. Il est crucial de souligner que la manipulation de fichiers système et la configuration de services nécessitent une connaissance avancée de la sécurité informatique et de la gestion de systèmes.

## Pour la modification ou suppression d'utilisateur
Assurez-vous d'avoir suivi correctement les étapes ci-dessus pour modifier le nom d'utilisateur ou l'adresse e-mail. En cas de suppression, il suffit simplement de supprimer l'utilisateur des trois fichiers mentionnés précédemment.

Pour que les modifications soient prises en compte dans le projet, veuillez relancer le service en utilisant la commande "Docker compose up --force recreate mail". Il est important de rappeler que la manipulation de fichiers système et la configuration de services nécessitent une connaissance approfondie de la sécurité informatique et de la gestion de systèmes.

# Logs
* Pour voir les logs du conteneur : docker logs mail

* Pour voir les logs de postfix : docker exec mail cat /var/log/postfix.log

* Pour voir les logs de dovecot : docker exec mail cat /var/log/dovecot.log

# Troubleshooting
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
