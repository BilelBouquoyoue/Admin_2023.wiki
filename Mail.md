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
* A. Solution PostFix : fondé par Google.
* B. Solution Exim : fondé par l'université de Cambridge.
* C. Solution SendMail : service le plus ancien.
* D. Solution Dovecot : service développé plus récemment avec de bonnes performances et une bonne sécurité.
* E. Solution Procmail : service largement utilisé dans les systèmes UNIX.
## Comparatif
|   | Solution  | Prix par an  | Taille | Backup  | Particularités | Utilisation | Protocol utilisé | Source |
|---|---|---|---|---| --- | --- | --- | --- |
| A  | PostFix  |  Gratuit & Opensource | 4,4MB | Backup MX | Rapide, admin friendly, documentation en français | Mail Transfer Agent | SMTP : 25 & 587 | https://fr.wikipedia.org/wiki/Postfix http://www.postfix.org/start.html https://dade2.net/7-best-linux-mail-servers/ |
|  B |  Exim |  Gratuit & Opensource | 1,8MB  | Backup MX  |  Flexibilité  | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://www.exim.org/ |
|   C|  Sendmail | Gratuit & Opensource  | 2,1 MB|  Backup MX   | Très critiqué pour sa lenteur, sa complexité et sa maintenance difficile | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://fr.wikipedia.org/wiki/Sendmail |
|   D|  Dovecot| Gratuit & Opensource  | 2,1 MB| Doveadm backup  | Hautes performances, admin friendly et bonne sécurité |  Mail Delivery Agent | IMAP : 143, POP3 : 110, IMAPS : 993, POP3S : 993 | https://www.dovecot.org/ https://fr.wikipedia.org/wiki/Dovecot https://guide.ubuntu-fr.org/server/dovecot-server.html |
|   E|  Procmail| Gratuit & Opensource  | 226 KB| les mails sont redirigés vers Mail/user  | Stable mais n'est plus maintenu depuis 2001 |  Mail Delivery Agent | POP3 : 110 , IMAP : 143 | https://fr.wikipedia.org/wiki/Procmail#:~:text=procmail%20est%20un%20agent%20de,%2C%20filtrer%20par%20exp%C3%A9diteur%2C%20etc http://www.linux-france.org/article/appli/procmail.html |