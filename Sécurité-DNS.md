# Menaces

Après la mise en place d'un serveur DNS il est très capital de penser à sa sécurité au risque des conséquences désastreuses que cela peut avoir sur notre infrastructure et même en perte financière pour l'entreprise. Les différents problèmes susceptibles sont:

* Spoofing d'adresse IP: dans ce type d'attaque, l'attaquant falsifie l'adresse IP source de la requête DNS pour tromper le serveur DNS. Cela peut être utilisé pour effectuer des attaques de phishing ou d'autres formes d'attaque. Pour empêcher l'usurpation d'adresse IP, on peut implémenter des techniques de filtrage d'adresse IP telles que des listes blanches et des listes noires.

* Attaques par déni de service (DDoS): Les serveurs DNS peuvent être l'objet de ce type  d'attaque.  Il consiste à submerger le serveur de requêtes, rendant ainsi le service indisponible. 
Pour lutter contre cela il faut que le serveur soit doter:   

        *  d'un pare-feu: il surveille et filtre le trafic afin d'éliminer les paquets suspects ou malveillants.
        *  la mise à jour régulière des logiciels
        *  la limitation de la bande passante afin que ce dernier stoppe le service si le trafic est excessif 
        *  la journalisation afin de garantir la traçabilité en cas d'attaque.

* Cache poisoning: C'est une attaque qui falsifie les enregistrements DNS afin de rediriger les utilisateurs vers des sites malveillants. Pour lutter contre cette attaque il faut la mise en place du DNSSEC (Domain Name System Security Extensions) afin de garantir l'intégrité des enregistrements et la validation de réponse

Pour notre projet nous mettrons en place le DNSSEC vu le peu de temps pour implémentr les autres aspects.

# Solutions existantes
L'une des solutions est l'achat d'un pare-feu. Le choix sera en fonction des besoins de l'entreprise. Dans le cas d'espèce on mettra l'accent sur le DNSSEC.
Différents fournisseurs DNSSEC offrent leurs services notamment, Cloudflare DNS, Google Public DNS, DNS Made Easy, Amazon Route 53, PowerDNS, Google Cloud DNS. Le tableau comparatif suivant réalisé montre les forces et faiblesses de chaque fournisseur. Il est à noter qu'il n'y a pas à proprement dire des avantages et ou  des faiblesses car le choix de chacun d'eux correspond à un besoin spécifique.


Fournisseur | Cloudflare | DNS Made Easy | Amazon Route 53 | PowerDNS | Google Cloud DNS
-- | -- | -- | -- | -- | --
Prise en charge | Oui | Oui | Oui | Oui | Oui
Génération de clés | Oui | Oui | Oui | Oui | Oui
Gestion DS | Oui | Oui | Oui | Oui | Oui
Validation des signatures | Oui | Oui | Oui | Oui | Oui
Configuration facile | Oui | Oui | Oui | Non | Oui
Fonctionnalités avancées | Oui | Oui | Oui | Oui | Oui
Support technique | Oui | Oui | Oui | Communauté | Oui
Coût | Gratuit/payant | Payant | Payant | Gratuit/payant | Payant

Pour la réalisation de ce travail le choix se porte sur le DNSSEC classique que nous avons mis en œuvre nous même.

Pour l'implémentation nous allons ajouter au Dockerfile soa les lignes suivantes pour la génération des clés de signature DNSSEC :

    # Génération des clés de signature DNSSEC
Après avoir lancé mon conteneur je vais dans le dossier dmz/soa j'exécute les commandes suivantes 
   * dnssec-keygen -a RSASHA256 -b 2048 -n ZONE m1-5.ephec-ti.be
   * dnssec-keygen -a RSASHA256 -b 2048 -n ZONE -f KSK m1-5.ephec-ti.be
Les fichiers suivants sont crées

        Km1-5.ephec-ti.be.+008+55303.key   Km1-5.ephec-ti.be.+008+55303.private    
 
        Km1-5.ephec-ti.be.+008+63362.key    Km1-5.ephec-ti.be.+008+63362.private  

Je crée le fichier [named.conf.option](https://github.com/BilelBouquoyoue/Admin_2023/wiki/named.conf.option)

J'ajoute à mon fichier zone les ligne suivantes:

   ; Enregistrements DNSSEC
    
    m1-5.ephec-ti.be. DNSKEY 256 3 8 (
         Km1-5.ephec-ti.be.+008+55303.key // Clé publique DNSKEY 1
        );

    m1-5.ephec-ti.be. RRSIG DNSKEY 8 2 86400 (
        20230525120000 20230425120000 12345 m1-5.ephec-ti.be.
         Km1-5.ephec-ti.be.+008+63362.private  // Signature DNSKEY 1
        );

* Signature des enregistrements 

dnssec-signzone -A -N INCREMENT -o m1-5.ephec-ti.be -t m1-5.ephec-ti.be.zone -k ./Km1-5.ephec-ti.be.+008+63362.key -f KSK




# Sources 

https://www.skyminds.net/serveur-dedie-mettre-en-place-dnssec/  consulté le 29/05/2023

Cours Administration système II EPHEC ; Consulté le 19/05/2023

https://www.akamai.com/fr/blog/trends/dnssec-how-it-works-key-considerations   Consulté le 19/05/2023

https://hotline.asdrad.com/configurer_dnssec. Consulté le 27/05/2023
