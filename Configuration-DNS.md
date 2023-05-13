# SOA interne

* Installation sur le serveur à base de: Ubuntu 22.04

apt-get update && apt-get upgrade -y  # Met à jour la liste des paquets disponibles et met à jour les paquets existants sur l'image

apt-get install tzdata net-tools iputils-ping dnsutils curl vim -y  # Installe les paquets tzdata, net-tools, iputils-ping, dnsutils, curl et vim sur l'image

ENV TZ="Europe/Brussels"  # Définit la variable d'environnement "TZ" avec la valeur "Europe/Brussels", ce qui définira le fuseau horaire par défaut du conteneur sur Bruxelles

apt-get install bind9 -y  # Installe le paquet bind9 sur l'image, qui est un serveur DNS populaire

mkdir -p /var/log/named/  # Crée un répertoire pour stocker les journaux de Bind

* Configuration du serveur
1. Fichier de configuration
    named.conf  # Définit les paramètres de fonctionnement du serveur DNS et les informations sur la zone:

options {
        directory "/var/cache/bind";

        allow-query {
                10.10.0.0/16;
                127.0.0.1/32;
        };

	allow-recursion { none; };
        recursion no;

        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
};


zone "." IN {
        type hint;
        file "/usr/share/dns/root.hints";
};


zone "localhost" IN {
        type master;
        file "db.local";
        allow-update { none; };
        notify no;
};

zone "127.in-addr.arpa" IN {
        type master;
        file "db.127";
        allow-update { none; };
        notify no;
};


zone "woodytoys.lab" IN {
	type master;
	file "/etc/bind/woodytoys.lab.zone";
	allow-update { none; };
	notify no;
};

zone "2.10.10.in-addr.arpa" IN {
	type master;
	file "/etc/bind/woodytoys.lab.reverse.zone";
	allow-update { none; };
	notify no;
};


logging {
        channel "misc" {
            file "/var/log/named/misc.log" versions 4 size 4m;
            print-time YES;
            print-severity YES;
            print-category YES;
        };
        channel "query" {
            file "/var/log/named/query.log" versions 4 size 4m;
            print-time YES;
            print-severity NO;
            print-category NO;
        };
        category default {
            "misc";
        };
        category queries {
            "query";
        };
};

    woodytoys.lab.zone # Zone qui traduit les noms de domaine en adresse ip

$ORIGIN woodytoys.lab.


$TTL 86400


@     IN     SOA    ns.woodytoys.lab.     hostmaster.woodytoys.lab. (
                    2001062501 ; serial


                    21600      ; refresh after 6 hours


                    3600       ; retry after 1 hour


                    604800     ; expire after 1 week


                    86400 )    ; minimum TTL of 1 day


      IN     NS     ns.woodytoys.lab.

      IN     MX     10      mail.woodytoys.lab.

ns           IN     A       10.10.2.2
www          IN     A       10.10.2.3
mail         IN     A       10.10.2.4


    woodytoys.lab.reverse.zone # Zone reverse traduit les ip en nom de domaine
$ORIGIN 2.10.10.in-addr.arpa.
$TTL 86400
@     IN     SOA    ns.woodytoys.lab.     hostmaster.woodytoys.lab. (
                    2001062501 ; serial
                    21600      ; refresh after 6 hours
                    3600       ; retry after 1 hour
                    604800     ; expire after 1 week
                    86400 )    ; minimum TTL of 1 day

      IN     NS     ns.woodytoys.lab.

2     IN     PTR    ns.woodytoys.lab.
3     IN     PTR    www.woodytoys.lab.
4     IN     PTR    mail.woodytoys.lab.

# Mise en place du service 
* Dans le dossier ou se trouve le Dockerfile:
docker build -t bind9
* Démarrage du conteneur en ouvrant les ports
docker run -d -p 53:53/tcp   53:53/udp --name soa_interne bind9 

* Test du service
dnsutils installé plus haut nous permet de pouvoir exécuter la commande dig 

En exécutant la commande dig <NomDeDomaine>, vous pouvez voir le résultat d'une requête DNS.
