# Menaces
On pourrait classer les menaces en 3 catégories; à savoir l'accessibilité aux données, l'intégrité et la confidentialité.

Tout comme le serveur web et le dns, il est constamment exposé sur internet. Ils ont en commun les menaces telles que l'attaque de déni de service distribué (DDoS), l'attaque de déni de service (DoS), l'attaques par force brute et le spoofing. Les menaces particulières au serveurs mail sont:

* Spams: Victimes d'attaques de spam, qui génèrent des milliers de courriers indésirables envoyés en masse,  peut entraîner une utilisation excessive des ressources du serveur et une diminution de la performance

* Phishing : Les attaques de phishing visent à tromper les utilisateurs en leur faisant croire qu'ils communiquent avec une entité légitime, telle qu'une institution financière, afin de leur soutirer des informations sensibles. 

* Attaques par hameçonnage (spear-phishing) : Les attaques par hameçonnage ciblées utilisent des informations spécifiques sur une personne ou une organisation pour les tromper et les inciter à révéler des informations confidentielles. Les serveurs de messagerie peuvent être utilisés pour distribuer des courriers d'hameçonnage ciblés.

# Solutions

Heureusement qu'il existe des solutions pour contrer les menaces citées plus hauts. On peut en citer:

* Le chiffrement: Il existe le chiffrement entre chaque  serveur et celui de bout en bout qui est recommandé (PGP ou et S/MIME).  Ce chiffrement fait référence aux données afin de garantir  leurs intégrités. Au delà de l'intégrité il est important  que la personne qui envoie le mail soit effectivement l'auteur d'où la nécessité du chiffrement TLS (Transport Layer Security) pour s'assurer de l'authentification du destinateur.

* Les filtres anti-spam

      * Les white-lists

      * Les black-lists
      * Les filtre bayésiens

      * Les filtres basés sur les checksums

      * Analyse heuristique

      * Les mécanismes SPF, DKIM et DMARC

Pour l'implémentation de notre travail nous avons choisi Amavis. Pourquoi avoir opté pour Avamis?
 
* Amavis va servir de glue pour passer les messages entrants à des filtres comme Clamav et Spamassassin.
Le module smtpd va se connecter à Amavis par une connexion TCP sur le port 10024 par défaut. Lorsqu'un message entrera sur smtpd, ce dernier le transmettra au service amavisd.

Celui-ci va filtrer le message en le passant à Clamav (et à Spamassassin s'il est en état de fonctionner).

Amavis va alors retransmettre un message à smtpd toujours par une connexion TCP, sur le port 10025 par défaut.


*  Open source: Comme toutes les licences open source, il offre généralement une plus grande liberté d'utilisation et de distribution par rapport aux licences propriétaires, il est gratuites ou disponibles à un coût beaucoup plus bas que les alternatives commerciales

* la gestion des spams et le blocage des virus: Vu la simplicité à sa mise en place et le temps qui reste il est suffisant. Il assure les deux fonctions essentielles dont nous avons besoin; à savoir le blocage des virus et éviter les spams

# Sources
Cours d'administration et système réseau II (EPHEC). Consulté le 15/05/2023

https://irp.nain-t.net/doku.php/200messagerie:020postfix2:060_amavis. Consulté le 19/09/2023