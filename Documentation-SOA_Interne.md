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

*  woodytoys.lab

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




