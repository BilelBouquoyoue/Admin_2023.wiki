# Menaces 

La vulnérabilité du serveur et des applications qui tournent dessus peuvent entrainer des menaces telles que:

* Comme pour le DNS nous avons aussi les attaques par déni de service (DoS) : ces attaques sont conçues pour saturer les ressources du serveur Web, rendant le service indisponible pour les utilisateurs légitimes.

* Injection de code :Telle que l'injection SQL ou l'injection de code malveillant, consiste à exploiter une faille de sécurité pour insérer un code malveillant dans l'entrée du serveur Web, ce qui peut entraîner de graves conséquences, comme la fuite d'informations sensibles ou la prise de contrôle du serveur.

* Cross-site scripting (XSS) : une attaque XSS consiste à injecter du code JavaScript malveillant dans une page Web, ce qui permet à un attaquant d'exécuter du code et d'effectuer des actions non autorisées sur le navigateur d'un utilisateur.

* Cross-Site Request Forgery (CSRF) : CSRF est une attaque dans laquelle un attaquant profite des autorisations accordées au navigateur d'un utilisateur sur un site Web pour forcer un utilisateur légitime à effectuer une action inattendue sur ce site Web.

* Vol ou divulgation d'informations sensibles : des informations sensibles telles que les identifiants de connexion, les données clients ou les données confidentielles peuvent être volées ou divulguées si les mesures de sécurité appropriées ne sont pas prises.

* Brute force et attaques par force brute : Une attaque par force brute consiste à essayer différentes combinaisons de mots de passe ou de clés d'authentification jusqu'à ce que la bonne combinaison soit trouvée. Cela peut être utilisé pour compromettre des comptes d'utilisateurs ou accéder à des ressources protégées.
Exploitation de vulnérabilités connues : si un serveur Web ou une application hébergée présente des vulnérabilités connues et qu'un correctif ou une mise à jour de sécurité est disponible, un attaquant peut exploiter ces vulnérabilités pour accéder au serveur.

* Divulgation d'informations due à une mauvaise configuration : si un serveur Web est mal configuré, des informations sensibles peuvent être exposées, ce qui peut donner aux attaquants des informations utiles pour planifier des attaques ultérieures.

* Man-in-the-middle (MITM) : lors d'une attaque MITM, un attaquant s'interpose entre un serveur Web et un utilisateur légitime, interceptant et manipulant les communications entre les deux parties.


## Solutions

La sécurisation du serveur est plus que vital car elle contient des informations très sensibles comme les fichiers de configurations et autres. Avec l’augmentation du télé travail les risquent s’accroissent d’où la nécessité d’investir dans la sécurité. Les principaux aspects à mettre en œuvre pour la  sécurité sont :

* Politique de la mise en place de mot de passe
Il consiste à:
     * Fixer une date d'expiration du mot de passe
     * Génération du mot de passe
     * Vérification à deux facteur
     * Hachage et salage des mots de passe.

* Mise en place du HTTPS
Il agit comme un protocole de communication pour sécuriser les communications entre deux systèmes ; par exemple, un navigateur et un serveur Web. Lorsque SSL est présent sur un serveur Web, toutes les informations entrantes et sortantes du serveur sont automatiquement cryptées. Cela empêche notamment les pirates d'obtenir des informations sensibles sur les visiteurs. Le protocole HTTPS utilise le protocole SSL/TLS pour le chiffrement et l'authentification. Il crypte les requêtes et les réponses HTTP, de sorte qu'un attaquant ne peut voir que des caractères aléatoires au lieu des détails de la carte de crédit, par exemple.

* Changer le port d'écoute du SSH
Par défaut le port d’écoute du ssh (Secure Shell) est le 22. L’idéal est de le changer pour éviter au moins les brutes forces automatiques. Le ssh est un protocole de communication qui permet le chiffrement des données symétrique et asymétrique. Il est recommandé d’utiliser le chiffrement asymétrique [a]

* Credential stuffing
Consiste à utiliser les identifiants d'un utilisateur d'un site web (nom d'utilisateur/email + mot de passe) de manière automatisée, afin de récupérer des informations sensibles appartenant à celui-ci, comme par exemple des informations bancaires. C'est une attaque qui peut être redoutable pour les utilisateurs utilisant toujours les mêmes identifiants sur tous les sites web.

* La mise en place de la séparation des différentes zones (interne et public) associé à une politique de pare feu, d'access list et surtout la mise à jour quotidienne des serveurs et des applications

# Sources
https://owasp.org/www-community/attacks/Credential_stuffing consulté le 17/05/2022 

https://www.codeur.com/blog/securiser-serveur/   consulté le 22/05/2023

https://www.ssh.com/academy/ssh  consulté le 22/05/2023

https://lean.fr/securiser-votre-serveur-web-en-10-etapes-42481.html consulté le 22/05/2023

https://www.weoneit.net/blog/solutions-informatiques/securiser-un-serveur-web-des-menaces-malintentionnees/ consulté le 22/05/2023

Cours d'Administration système et réseau II (EPHEC) consulté le 15/05/2022
