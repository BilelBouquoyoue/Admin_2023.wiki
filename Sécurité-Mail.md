# Biens à protéger
## Ports du serveur
Le serveur mail doit pouvoir limiter l'ouverture des ports uniquement sur ceux nécessaires à l'envoi et à la réception pour réduire la surface d'attaque (hardening).
Il s'agit de la première étape à mettre en oeuvre afin de sécuriser le service.

## Disponibilité
Dès lors qu'un serveur mail existe sur internet, il sera forcément victime d'attaques DOS, ou du moins soumis à un grand nombre de tentatives de connexion.
Ces connexions risquent de ralentir le serveur et de polluer les logs, agrandissant la taille de ceux-ci.

## Confidentialité
Seuls les utilisateurs ayant un compte pourront se connecter, une authentification sera obligatoire.
Pour cela, une méthode de login sera sélectionnée et un protocole d'authentification sera mis en place sur notre MSA.
Il faut s'assurer que les données des mails soient sécurisées ainsi que les mots de passe. Ceux-ci devront être chiffrés pour éviter d'être interceptés.

## Integrité
Un mail doit pouvoir être vérifiable par son destinataire, il faut garantir qu'il provient bien de nous avec une signature de notre serveur.

## Propreté du courriel
Le serveur mail doit pouvoir accepter du courrier venant de l'extérieur mais celui-ci doit être garanti sans virus et sans spam afin de conserver une boite de réception saine.
Bien qu'il soit évident que les virus sont à interdire, les spams sont tout aussi gênants dans le cadre d'une entreprise car ils entravent le temps de travail d'un employé et prennent de la place, diminuant ainsi la productivité.

## Le serveur ne doit pas servir de relai ouvert
Seuls les mails provenant du domaine interne sont autorisés à quitter le serveur (@l2-2.ephec-ti.be ou @mail.l2-2.ephec-ti.be).
Les redirections de mail sont interdites.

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

https://irp.nain-t.net/doku.php/200messagerie:020postfix2:060_amavis. Consulté le 19/09/2023