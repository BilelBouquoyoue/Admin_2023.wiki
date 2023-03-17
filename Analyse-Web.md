## Auteur : Noé Libon

# Besoins
Sur base du cahier des charges, nous avons identifié les services web suivants :
### 1. Le portail web public (site vitrine) qui présente les produits de la société Woodytoys
> * Accessible depuis https://www.woodytoys.be
> * Page statique en HTML/CSS
> * Accessible partout depuis Internet
### 2. Le site de vente
> * Accessible depuis https://b2b.woodytoys.be
> * Site dynamique en PHP/MySQL
> * Accessible uniquement aux revendeurs B2B au travers d'Internet
### 3. Le site de gestion interne
> * Accessible depuis http://woodytoys.lab (pas mentionné dans le cahier des charges)
> * Écrit en PHP/MySQL
> * Accessible au personnel de l'entreprise uniquement au travers de l'intranet

Note : le site de vente en ligne et le site de gestion interne sont alimentés par une même DB tournant en MySQL.

![image](https://user-images.githubusercontent.com/82592862/226063154-ab7066e9-9cce-4426-a669-43668be27940.png)

# Critères de comparaison
* Prix : Comme il s’agit d’un projet réalisé par des étudiants, nous avons des budgets extrêmement limités (voir nuls). Dans ce contexte, nous privilégions les solutions « open source » qui bénéficient d’une bonne réputation et d’une grande communauté de support
* OS : Dans le cadre u projet, on préfèrera une solution basée sur Linux
* Support PHP et MySQL : Il s’agit d’un critère essentiel et critique (support des modules PHP/MySQL et sa facilité d’intégration)
* Sécurité : Il s’agit d’un critère essentiel pour tous les services exposés sur Internet (24/7)
* Performances : Ce critère est tout à fait secondaire mais il sera quand-même considéré pour la bonne pratique

# Solutions possibles
Pour répondre aux besoins fonctionnels exprimés au-dessus, nous aurons besoin d’un ou plusieurs serveurs web pour héberger nos 3 services ainsi que d’une base de données.

Nous comparons ci-dessous les 3 solutions de serveur web les plus fréquemment répandues selon Wikipédia (1).

| | _Apache_ | _Nginx_ | _IIS_ |
| --- | --- | --- | --- |
| **Licence** | Open source/gratuit (6) | Open source/gratuit (7) | Microsoft/payant (4) |
| **OS** | UNIX/Windows (6) | Linux/Windows/macOS (7) | Windows (5) |
| **Support PHP** | Oui (8) | Oui (*) (9) | Oui (4) |
| **Support MySQL** | Oui | Oui (*) | Oui (mais pas adapté)(**) |
| **Sécurité (\*\*\*)** | Bonne | Excellente | Bonne |
| **Performances** | Bonnes (2) | Trés élevées pour du contenu statique (2) | Bonnes (5) |

(*) Nginx n'est pas idéal pour gérer des requêtes complexes et dynamiques telles que PHP/MySQL (2).
En effet, il existe essentiellement deux types de serveur web :

* Les serveurs généralistes tels que Apache (process-based) capables de traiter n’importe quel type de requête grâce à l’utilisation de nombreux modules existants. Cela permet notamment de traiter des requêtes complexes, lourdes et dynamique (typiquement accès base de données, etc.) (3)

* Les serveurs nouvelle génération tels que Nginx (event-driven) qui ont été conçu pour augmenter les performances et traiter en parallèle des millions de requêtes simples, légères (typiquement du contenu statique tel que pages web statiques, image, etc.) (3)

(**) La plateforme IIS est prévue pour tourner avec la suite des produits Microsoft (SQL Server, .NET). (4)

(***) Les serveurs web génériques (Apache et IIS) qui supportent de nombreux modules s’exposent naturellement à plus de vulnérabilités que les serveurs plus spécifiques (Nginx) qui sont plus limités en fonctionnalités mais donc aussi en vulnérabilité.

# Choix et justification
* Nous avons décidé d’éliminer la solution IIS pour son coût et sa limitation d’OS (vu que nous tournons sous Ubuntu). En effet IIS est prévu pour tourner sur du Windows. (5) De plus, IIS n'est pas open source et n'est donc pas gratuit, ce qui est problématique pour un projet étudiant.
* Nous avons décidé d’utiliser Apache car la solution Nginx apporte essentiellement un gain de performance qui n’est pas relevant dans notre cas.

# Sources
(1) Serveurs web : https://fr.wikipedia.org/wiki/Serveur_web

(2) Apache vs Nginx : https://www.digitalocean.com/community/tutorials/apache-vs-nginx-practical-considerations

(3) Architectures : https://www.litespeedtech.com/products/litespeed-web-server/features/event-driven-architecture

(4) IIS : https://www.iis.net/overview

(5) IIS : https://en.wikipedia.org/wiki/Internet_Information_Services

(6) Apache : https://en.wikipedia.org/wiki/Apache

(7) Nginx : https://en.wikipedia.org/wiki/Nginx

(8) Support PHP Apache : https://www.php.net/manual/en/book.apache.php

(9) Support PHP Nginx : https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/