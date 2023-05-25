# Biens à protéger
## Ports du serveur
Pour renforcer la sécurité du service, il est essentiel que le serveur de messagerie limite l'ouverture des ports aux seuls ports nécessaires à l'envoi et à la réception des e-mails. Cette mesure vise à réduire la surface d'attaque (hardening) et constitue la première étape essentielle pour sécuriser le service.

## Disponibilité
Lorsqu'un serveur de messagerie est en ligne, il est inévitablement exposé à des attaques de type DOS (Déni de Service) ou, du moins, à un grand nombre de tentatives de connexion malveillantes. Ces connexions ont le potentiel de ralentir le serveur et de saturer les journaux d'activité, augmentant ainsi leur taille.

## Confidentialité
L'accès au serveur de messagerie sera réservé aux utilisateurs disposant d'un compte et l'authentification sera obligatoire. À cet effet, une méthode de connexion sera choisie et un protocole d'authentification sera mis en œuvre sur notre MSA (Mail Server Application).
Il est primordial de garantir la sécurité des données des e-mails ainsi que des mots de passe. Ces derniers doivent être chiffrés pour prévenir toute interception indésirable.

## Integrité
Un mail doit pouvoir être vérifiable par son destinataire, il faut garantir qu'il provient bien de nous avec une signature de notre serveur.

## Propreté du courriel
Le serveur de messagerie doit être capable d'accepter des courriers provenant de l'extérieur, mais il est essentiel de garantir qu'ils sont exempts de virus et de spams afin de maintenir une boîte de réception saine.
Alors qu'il est évident que les virus doivent être strictement interdits, les spams sont tout aussi problématiques dans un environnement professionnel, car ils perturbent le temps de travail des employés et occupent de l'espace, ce qui réduit la productivité.

## Le serveur ne doit pas servir de relai ouvert
Seuls les e-mails provenant du domaine interne (@l2-2.ephec-ti.be ou @mail.l2-2.ephec-ti.be) sont autorisés à être envoyés depuis le serveur. Les redirections de courrier électronique sont strictement interdites.

## Usurpation d'identité
Il faut empêcher l'utilisation de notre nom de domaine par des serveurs tiers pour envoyer des mails.


# Menaces
On pourrait classer les menaces en 3 catégories; à savoir l'accessibilité aux données, l'intégrité et la confidentialité.

Tout comme le serveur web et le dns, il est constamment exposé sur internet. Ils ont en commun les menaces telles que l'attaque de déni de service distribué (DDoS), l'attaque de déni de service (DoS), l'attaques par force brute et le spoofing. Les menaces particulières au serveurs mail sont:

* Spams: Victimes d'attaques de spam, qui génèrent des milliers de courriers indésirables envoyés en masse,  peut entraîner une utilisation excessive des ressources du serveur et une diminution de la performance

* Phishing : Les attaques de phishing visent à tromper les utilisateurs en leur faisant croire qu'ils communiquent avec une entité légitime, telle qu'une institution financière, afin de leur soutirer des informations sensibles. 

* Attaques par hameçonnage (spear-phishing) : Les attaques par hameçonnage ciblées utilisent des informations spécifiques sur une personne ou une organisation pour les tromper et les inciter à révéler des informations confidentielles. Les serveurs de messagerie peuvent être utilisés pour distribuer des courriers d'hameçonnage ciblés.

* Attaques Brute Force ou DOS: forte probabilité avec risques élevés/très élevés selon le contenu des mails du compte de l'entreprise.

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

* https://irp.nain-t.net/doku.php/200messagerie:020postfix2:060_amavis. Consulté le 19/09/2023
* https://wiki.archlinux.org/title/Amavis Consulté le 22/09/2023
* https://upcloud.com/resources/tutorials/secure-postfix-using-lets-encrypt Consulté le 22/09/2023
* https://docs.digitalocean.com/support/how-can-i-renew-lets-encrypt-certificates/ Consulté le 22/09/2023