## Besoin techniques 
* Une adresse mail pour chaque employé avec un format comme celui-ci: nom.prenom@woodytoys.be.
* Deux adresses génériques : 
                             1. [contact@woodytoys.be](mailto:contact@woodytoys.be) -> vers la secrétaire.
                             2. [b2b@woodytoys.be](mailto:b2b@woodytoys.be) -> vers les commerciaux
Les employés doivent pouvoir consulter leur mails et en envoyer via un client mail classique. De plus, ils doivent pouvoir utiliser leurs mails en déplacement, cela implique donc un accès externe au serveur DNS de l'entreprise. Nous allons mettre en place deux serveurs (Mail Transfert Agent & Mail Delivery Agent).
* Un serveur chargé de l'envoi des mails.
* Un serveur chargé de la réception et du stockage. 

## Les solutions possibles
* ## Descriptif des solutions possibles
* Dovecot : un service développé plus récemment qui offre de bonnes performances et une sécurité solide.
* PostFix : un service fondé par Google.
* SendMail : le service le plus ancien.
* Procmail : un service largement utilisé dans les systèmes UNIX.
* Exim : un service fondé par l'Université de Cambridge.


## Tableau comparatif
| Solution  | Coût annuel  | Taille | Backup  | Particularités | Utilisation | Protocol utilisé |
|---|---|---|---| --- | --- | --- |
| PostFix (4)  |  Gratuit & Opensource | 4,4MB | Backup MX | Rapide, admin friendly, documentation en français | Mail Transfer Agent | SMTP : 25 & 587 |
|  Exim (5) |  Gratuit & Opensource | 1,8MB  | Backup MX  |  Flexibilité  | Mail Transfer Agent | SMTP 25 |
|  Sendmail (9) | Gratuit & Opensource  | 2,1 MB|  Backup MX   | Très critiqué pour sa lenteur, sa complexité et sa maintenance difficile | Mail Transfer Agent | SMTP 25 |
|  Dovecot (8) | Gratuit & Opensource  | 2,1 MB| Doveadm backup  | Hautes performances, admin friendly et bonne sécurité |  Mail Delivery Agent | IMAP : 143, POP3 : 110, IMAPS : 993, POP3S : 993 |
|  Procmail (2)| Gratuit & Opensource  | 226 KB| les mails sont redirigés vers Mail/user  | Stable mais n'est plus maintenu depuis 2001 |  Mail Delivery Agent | POP3 : 110 , IMAP : 143 | 

### Exim vs Postfix vs Sendmail
![image](https://user-images.githubusercontent.com/56070747/225903416-99233be7-599c-4569-8a89-1586f14f18ba.png)
(1)


## Notre choix + justification
En ce qui concerne le choix du MTA, nous avons opté pour Postfix car il s'agit du service le plus répandu. La documentation en français est un atout considérable, d'autant plus que ce service est connu pour être très facile à administrer(3). De plus, le fait que le service soit géré par Google inspire confiance et garantit une certaine qualité. Bien que Postfix soit plus lourd que ses concurrents, la différence de poids n'est pas suffisamment importante pour constituer un obstacle majeur. De plus, Postfix est compatible avec le MDA que nous avons choisi, décrit ci-dessous.(4)

Pour le MDA, notre analyse nous a conduit à sélectionner Dovecot comme la solution la plus adaptée. Cette solution présente de nombreux avantages, pour un poids réduit de seulement 2,1 Mo. Elle est régulièrement mise à jour, et offre une documentation en anglais claire et compréhensible. Dovecot est l'un des serveurs IMAP les plus performants tout en offrant la compatibilité avec les formats standard mbox et Maildir(8). Cette solution est optimisée pour offrir uniquement ce qui est nécessaire pour le client, sans rien de superflu. De plus, Dovecot est capable de gérer certaines erreurs par elle-même, ce qui facilite grandement la maintenance. La migration des données depuis des serveurs IMAP et POP3 existants est également très facile, ce qui confirme sa grande flexibilité. Dovecot se distingue également par sa sécurité, car elle offre une prime de 1000€ aux personnes qui découvrent des failles de sécurité. Enfin, de nombreux plugins sont disponibles pour améliorer la solution, notamment un service de backup exclusif à Dovecot : Doveadm backup.

C'est pour toutes ces raisons que nous avons choisi ces services, qui offrent fiabilité, simplicité, puissance et flexibilité.

## Éléments de configuration pour installer Postfix
- [ ] Vérifier le bon fonctionnement du service DNS.
- [ ] Ajouter le serveur MX pour le DNS dans le SOA.
- [ ]  Installer Postfix et configurer le serveur en tant que SMTP ou SMTPS pour le chiffrement.
- [ ]  Installer Dovecot et configurer le serveur en tant que POP3 et IMAP, ou POP3S et IMAPS pour le chiffrement.
- [ ]  Attribuer une adresse mail à chaque employé.
- [ ]  Créer les addresses contact@woodytoys.be et b2b@woodytoys.be.
- [ ]  Vérifier que les emails sont accessibles depuis l'entreprise et de l'extérieur.
- [ ]  Vérifier que les emails peuvent être envoyés depuis l'entreprise et de l'extérieur.

## Les sources : 
* (1) Comparaison Exim/Postfix/Sendmail : https://mailtrap.io/blog/postfix-sendmail-exim/ _Consulté le 11/03/2023_
* (2) Procmail: https://serverfault.com/questions/876336/is-it-safe-to-use-procmail-in-2017 _Consulté le 10/03/2023_
* (3) Postfix : https://fr.wikipedia.org/wiki/Postfix _Consulté le 10/03/2023_
* (4) Postfix : http://x.guimard.free.fr/postfix/ _Consulté le 10/03/2023_
* (5) Exim : https://dade2.net/ _Consulté le 6/03/2023_
* (6) Dovecot : https://www.dovecot.org/ _Consulté le 6/03/2023_
* (7) Comparaison Exim/Postfix/Sendmail : https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/ _Consulté le 6/03/2023_
* (8) Dovecot : https://www.logiciel-libre.org/s/dovecot/#:~:text=Dovecot%20est%20donc%20un%20outil,'ensemble%20de%20l'entreprise. _Consulté le 11/03/2023_
* (9) Sendmail : https://boowiki.info/art/logiciel-multi-plateformes/sendmail.html _Consulté le 11/03/2023_