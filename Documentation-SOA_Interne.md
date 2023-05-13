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

woodytoys.lab.zone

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


Woodytoys.lab.reverse.zone: La zone inversée, traduit une adresse ip en noms de domaine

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





named.conf: Contient la configuration globale du service DNS du serveur de noms primaire et regroupe les autres fichiers de configuration.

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

