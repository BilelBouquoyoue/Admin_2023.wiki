# Besoins
Sur base du cahier des charges, nous avons identifiés les services web suivants :
1. Le portail web public (site vitrine) qui présente les produits de la société Woodytoys
> * Accessible depuis https://www.woodytoys.be
> * Page statique en HTML/CSS
> * Accessible partout depuis Internet
2. Le site de vente
> * Accessible depuis https://b2b.woodytoys.be
> * Site dynamique en PHP/MySQL
> * Accessible uniquement aux revendeurs B2B au travers d'Internet
3. Le site de gestion interne
> * Accessible depuis http://woodytoys.lab
> * Écrit en PHP/MySQL
> * Accessible au personnel de l'entreprise uniquement au travers de l'intranet

Note : le site de vente en ligne et le site de gestion interne sont alimentés par une même DB tournant en MySQL.

# Critères de comparaison
* Prix : Comme il s’agit d’un projet réalisé par des étudiants, nous avons des budgets extrêmement limités (voir nuls). Dans ce contexte, nous privilégions les solutions « open source » qui bénéficient d’une bonne réputation et d’une grande communauté de support
* Support PHP et MySQL : Il s’agit d’un critère essentiel et critique (support des modules PHP/MySQL et sa facilité d’intégration)
* Sécurité : Il s’agit d’un critère essentiel pour tous les services exposés sur Internet (24/7)
* Performances : Ce critère est tout à fait secondaire mais il sera quand-même considéré pour le bonne pratique