# Introduction
Après analyse, le choix s'est porté sur BIND9 (Berkley Internet Name Daemon) car c'est le serveur DNS le plus utilisé et qui correspond le mieux à notre cahier de charge.
Plus d'information sur l'analyse DNS: (lien vers la page analyse dns)

# Organisation des configurations

* Arborescence SOA interne

    /

     ├── named.conf

     ├── woodytoys.lab.zone

     ├── woodytoys.lab.reverse.zone

     └── Dockerfile  

[woodytoys.lab.zone](https://github.com/BilelBouquoyoue/Admin_2023/wiki/woodytoys.lab.zone)

Woodytoys.lab.zone, référence le fichier zone de configuration.  Un fichier de zone direct permet de traduire un nom domaine en adresse IP. Autrement il fait correspondre  une adresse ip à chaque serveur de nom. Ce fichier contient des enregistrements de type 
* A(Adress): Associe un nom de domaine à une adresse IPv4
* AAAA(IPv6 Adress): Associe un nom de domaine à une adresse IPv4
* MX(Mail Exchange): spécifie le serveur de messagerie (SMTP) responsable de la distribution des e-mail pour un domaine
*NS(Name Server): Spécifie le nom du serveur de noms autorisé pour un domaine donné.
* SOA(Start Of Authority): Spécifie les informations d'autorité pour un domaine.
*TXT(Text): Stock du texte libre associé à un nom de domaine, par exemple pour ajouter des informations de validation de propriété de domaine ou pour spécifier des politiques de sécurité.

Il en existe d'autres comme, SRV(Service), PTR(Pointer), SPF(Sender Policy Framework), etc.
CNAME

[Plus d'info sur ](https://www.cloudflare.com/fr-fr/learning/dns/dns-records/)


[Woodytoys.lab.reverse.zone](https://github.com/BilelBouquoyoue/Admin_2023/wiki/woodytoys.lab.reverse.zone): La zone inversée, traduit une adresse ip en noms de domaine

    
[named.conf](https://github.com/BilelBouquoyoue/Admin_2023/wiki/named.conf): Contient la configuration globale du service DNS du serveur de noms primaire et regroupe les autres fichiers de configuration.

   
# Maintenance

Modifications du service DNS

Pour modifier une configuration il faut se rendre dans le bon fichier et 'updater ' la ligne en question, en ajouter ou la supprimer.

Après la modification il faut faire les commandes suivantes pour que le changement soit effectif.
    named -g
ou 
    docker stop <nom du conteneur>
    docker start <nom du conteneur>


# Mise à jour
Pour une mise à jour du serveur BIND9, il faut ajouter les lignes suivantes à son Dockerfile:
    RUN apt-get update && apt-get upgrade -y
  
# Troubleshooting
D'une manière non exhaustives, voici les commandes qui permtennt de faire du debugging:
* dig permet de faire une requête à un résolveur DNS afin de vérifier qu'il répond.

* nmap permet de vérifier quels ports sont ouverts.

* ipconfig permet de :

    * Vérifier que le client dispose d’une adresse IP, d’un masque de sous-réseau et d’une passerelle par défaut valides pour le réseau auquel il est attaché et utilisé.
    * Vérifier les serveurs DNS répertoriés dans la sortie et vérifier que les adresses IP répertoriées sont correctes.

* ping permet de vérifier que le client peut contacter un serveur DNS en exécutant une commande ping sur le serveur DNS préféré par son adresse IP.

* nslookup permet de vérifier si le serveur peut répondre aux clients DNS.

* curl permet d'aller rechercher l'HTML d'un site en fonction de l'IP ou de son URL.

* named-checkzone permet de vérifier que le fichier de zone est bien configuré. La commande renvoie OK si la configuration n'a rencontrée aucun problème.

* named-checkzone [nom de zone] [nom du fichier de zone].

Vérifier les logs dans les fichiers queries.log, config.log, global.log, et enfin securite.log.

# Erreurs fréquentes
* Configurer le firewall pour permettre l'accès au port 53.
Lorsque le firewall est malheureusement mal configuré, il pourrait bloquer le port 53 et donc son accès.
* Des erreurs peuvent survenir lorsqu'un port est déjà utilisé par un container.
* Une mauvaise configuration des fichiers de zone peuvent provoquer des erreurs. Cela fait souvent référence à des erreurs de syntaxe (l'oubli d'un ".").

# Sources
* (https://www.cloudflare.com/fr-fr/learning/dns/dns-records/)
* (https://wiki.debian.org/Bind9)
* (https://debian-facile.org/atelier:chantier:dns-bind9-sur-wheezy)
* (https://qastack.fr/server/409190/how-to-properly-configure-bind-forward-zone-for-an-internal-dns-server)
* (https://www.installerunserveur.com/configuration-bind9)
* (https://www.anthedesign.fr/hebergement-web/zone-dns/)
* (https://wiki.debian.org/fr/Bind9MasterSlave)
* (http://www.linux-france.org/article/memo/dns.old/node5.html)