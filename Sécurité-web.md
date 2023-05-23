# Menaces et solutions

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
Par défaut le port d’écoute du ssh (Secure Shell) est le 22. L’idéal est de le changer pour éviter au moins les bruteforces automatiques Le ssh est un protocole de communication qui permet le chiffrement des données symétrique et asymetrique. Il est recommandé d’utiliser le chiffrement asymétrique [a]


## Credential stuffing
Consiste à utiliser les identifiants d'un utilisateur d'un site web (nom d'utilisateur/email + mot de passe) de manière automatisée, afin de récupérer des informations sensibles appartenant à celui-ci, comme par exemple des informations bancaires. C'est une attaque qui peut être redoutable pour les utilisateurs utilisant toujours les mêmes identifiants sur tous les sites web.

L'une des causes de ces vols d'identifiants peut se faire à cause du phishing, c'est à dire qu'un site malveillant a imité le formulaire de connexion du vrai site web pour faire croire à l'utilisateur qu'il s'y est connecté.

# Sources
* [(1)](https://owasp.org/www-community/attacks/Credential_stuffing) Credential stuffing
https://www.codeur.com/blog/securiser-serveur/   consulté le 22/05/2023

[a](https://www.ssh.com/academy/ssh)  consulté le 22/05/2023

(https://lean.fr/securiser-votre-serveur-web-en-10-etapes-42481.html consulté le 22/05/2023](https://lean.fr/securiser-votre-serveur-web-en-10-etapes-42481.html%20consult%C3%A9%20le%2022/05/2023)

(https://www.weoneit.net/blog/solutions-informatiques/securiser-un-serveur-web-des-menaces-malintentionnees/)