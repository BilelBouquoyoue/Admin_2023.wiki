# Besoins fonctionnels
-	Services de conteneurisation
-	Accès aux services externes
-	Solution basée sur le développement durable
# Besoins techniques
-	Support de la conteneurisation : Voulant utiliser Docker et Docker Compose, nous devons utiliser un hébergeur qui prend en compte ses technologies et aussi veiller à ce qu’il dispose d’une infrastructure qui permet la création, la gestion et l’exécution des conteneurs Docker.
-	Accès aux services internes : L’accès aux services internes tels que les adressages et la sécurité d’accès via VPN nous pousse à choisir un hébergeur qui dispose de la connectivité. Il doit aussi avoir des outils de gestions des accès permettent de contrôler d’accès aux services internes.
-	Développement durable. L’hébergeur cloud doit tenir compte des questions environnementales ; telles que les sources d’énergie renouvelable pour les data center ou un programme de gestion de l’énergie pour la réduction de leur consommation.
En résumé le choix de l’hébergeur cloud doit répondre aux besoins techniques des technologies à utiliser, de l’accès aux services internes de manière sécurisée et qu’il respecte les critères de développement durable.
# Choix des solutions d’hébergement
Il y a plusieurs possibilités d’hébergement à savoir :
-VPS ( Virtual Privat Server) : C’est un serveur virtuel qui est hébergé sur une infrastructure physique partagée. Chaque utilisateur peut installer ses propres applications et logiciels et peut y avoir accès grâce au root. Les avantages sont la flexibilité, la personnalisation et le coût inférieur par rapport au serveur dédié. Comme inconvénients, la limitation des ressources et des performances et manque de contrôle sur l’infrastructure physique.
- Hébergement dédié : c’est un serveur physique loué par un seul utilisateur. Il dispose d’un accès root complet et d’un contrôle total sur l’infrastructure. Etant dédié à un seul utilisateur il y a plus de possibilités en termes de performance, le contrôle et de sécurité. Le grand inconvénient est le coût élevé ; à cela s’ajoute le manque de flexibilité, et la complexité de la gestion des serveurs.
- Hébergement partagé :  Les utilisateurs partagent les mêmes ressources sur un même serveur physique. Le coût est abordable ; de même que la facilité de la mise en place et la gestion
- Hébergement cloud : Il est basé sur le cloud computing où les ressources sont fournies en tant que service via internet.
Les inconvénients incluent la dépendance vis-à-vis de l'infrastructure cloud, la sécurité des données, la disponibilité limitée des applications critiques en cas de panne de réseau et la complexité de la gestion des données. Au-delà de ces quelques aspects négatifs, il offre beaucoup d’avantage à savoir :
•	La flexibilité : Il permet aux utilisateurs de déployer des ressources informatiques en fonction de leurs besoins, sans avoir à acheter ou à installer du matériel supplémentaire. Les ressources peuvent être ajustées à la hausse ou à la baisse en fonction des besoins de l'utilisateur, ce qui permet une grande souplesse dans la gestion des charges de travail.
•	La scalabilité : L'hébergement cloud permet de faire face à des pics de charge en ajoutant rapidement des ressources supplémentaires. La scalabilité permet également d'ajuster la capacité de stockage ou de traitement en fonction de l'évolution des besoins de l'entreprise.
•	La haute disponibilité : Les hébergeurs cloud sont équipés de systèmes de redondance pour garantir la disponibilité des services. En cas de panne d'un serveur, les ressources sont automatiquement déplacées vers un autre serveur, ce qui minimise les temps d'arrêt.
•	La réduction des coûts : Il favorise la réduction des coûts d'investissement et d'exploitation en éliminant la nécessité d'acheter et de gérer du matériel informatique, ainsi qu'en permettant une meilleure utilisation des ressources.
•	Accès facile à distance : Il permet aux utilisateurs d'accéder à leurs applications et données à partir de n'importe quel endroit avec une connexion Internet. Cela offre une grande flexibilité pour les travailleurs distants ou les équipes réparties géographiquement.
 

Pour notre projet nous avons choisi l’hébergement cloud car il répond le mieux à nos besoins en termes de flexibilité, scalabilité et de coût.

# Choix de l'hébergeur cloud
Le choix de notre hébergeur web tient compte des 3 critères des besoins fonctionnels à savoir:
* Services de conteneurisations
* Accès aux services externes
* Solution basée sur le développement durable
Les hébergeurs répondants à ses critères sont nombreux cependant nous allons en évoquer que 3 qui sont: Amazon Web Service(AWS), Microsoft Azure, Google cloud Platform (GCP).
Les facteurs de comparaison sont: les services fournis, l'excellent niveau de support, le prix, les options, la redondance des données, la latence la disponibilité des services, la sécurité et l'empreinte carbone.

![image](https://user-images.githubusercontent.com/93136077/224272873-6aee2ab4-ad2c-40f8-ab1f-2638f8df4dc2.png)
Source :  https://intellipaat.com/blog/aws-vs-azure-vs-google-cloud/


![image](https://user-images.githubusercontent.com/93136077/224273155-dfefecab-9a02-4391-bf62-660af5ba7e04.png)
Source :  https://intellipaat.com/blog/aws-vs-azure-vs-google-cloud/

![image](https://user-images.githubusercontent.com/93136077/224273232-c7f00768-e2f5-4ce0-9a67-d26fe73eaae2.png)
Source : https://www.hebergeurcloud.com/comparaison-prix-cloud-aws-contre-microsoft-azure-contre-google-cloud-contre-ibm-cloud/


La comparaison de ces 3 fournisseurs montre que chacun a ses forces et ses faiblesses. La plupart du temps ils offrent les mêmes services avec des noms différents. Pour notre travail nous avons choisis AWS car ce dernier au delà la réduction de son empreinte carbone par l'utilisation des énergies renouvelable pour alimenter ses Data Center comme ses concurrents, il encourage ses clients via des programmes de recyclage de matériels. A cela s'ajoute pleins de formations presque gratuites pour acquérir plus de compétences.


