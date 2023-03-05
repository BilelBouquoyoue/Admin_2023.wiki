## Besoin techniques 
* Une adresse mail pour chaque employé avec un format comme celui-ci: nom.prenom@woodytoys.be.
* Deux adresses génériques : 
                             1. [contact@woodytoys.be](mailto:contact@woodytoys.be) -> vers la secrétaire.
                             2. [b2b@woodytoys.be](mailto:b2b@woodytoys.be) -> vers les commerciaux
Les employés doivent pouvoir consulter leur mails et en envoyer via un client mail classique. De plus, ils doivent pouvoir utiliser leurs mails en déplacement, cela implique donc un accès externe au serveur DNS de l'entreprise. Nous allons mettre en place deux serveurs (Mail Transfert Agent & Mail Delivery Agent).
* Un serveur chargé de l'envoi des mails.
* Un serveur chargé de la réception et du stockage. 

## Les solutions possibles* Dovecot : service développé plus récemment avec de bonnes performances et une bonne sécurité.
* ## Descriptif des solutions possibles
* Dovecot : service développé plus récemment avec de bonnes performances et une bonne sécurité.
* PostFix : fondé par Google.
* SendMail : service le plus ancien.
* Procmail : service largement utilisé dans les systèmes UNIX.
* Exim : fondé par l'université de Cambridge.


## Tableau comparatif
|   | Solution  | Coût annuel  | Taille | Backup  | Particularités | Utilisation | Protocol utilisé |
|---|---|---|---|---| --- | --- | --- |
| A  | PostFix  |  Gratuit & Opensource | 4,4MB | Backup MX | Rapide, admin friendly, documentation en français | Mail Transfer Agent | SMTP : 25 & 587 |
|  B |  Exim |  Gratuit & Opensource | 1,8MB  | Backup MX  |  Flexibilité  | Mail Transfer Agent | SMTP 25 |
|   C|  Sendmail | Gratuit & Opensource  | 2,1 MB|  Backup MX   | Très critiqué pour sa lenteur, sa complexité et sa maintenance difficile | Mail Transfer Agent | SMTP 25 |
|   D|  Dovecot| Gratuit & Opensource  | 2,1 MB| Doveadm backup  | Hautes performances, admin friendly et bonne sécurité |  Mail Delivery Agent | IMAP : 143, POP3 : 110, IMAPS : 993, POP3S : 993 |
|   E|  Procmail| Gratuit & Opensource  | 226 KB| les mails sont redirigés vers Mail/user  | Stable mais n'est plus maintenu depuis 2001 |  Mail Delivery Agent | POP3 : 110 , IMAP : 143 | 