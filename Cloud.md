# Besoins fonctionnels
-	Services de conteneurisations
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
Les hébergeurs répondants à ses critères sont nombreux cependant nous allons en évoquer que 3 qui sont:
* Google Cloud Platform:
Ses services de conteneurisations se basent sur Google Kubernetes Engines (GKE) et Google Cloud Run.
Pour les connectivités externes, il utilise des services comme Google Cloud Interconnect  et Google Virtual. Il a comme objectif principal d'atteindre une empreinte carbone nette zéro d'ici 2030.

* Microsoft Azure: Azure Kubernetes  Service (AKS) et Azure Container Instances (ACI) gèrent le services de conteneurisation. Pour la connectivité il y a les services externes tels que Azure Virtual Network et Azure ExpressRoute. Microsoft s'est aussi fixé le même objectif pour l'environnement comme Google Cloud Paltform 

* AWS:
Il utilise un service de conteneurisation  appelé Amazon Elastic Container Services (ECS). A cela s'ajoute un service Kubernetes; Amazon Elastic  Kubernetes Services(EKS) qui permet le déploiement, la gestion et la mise en place des applications Kubernetes.
En ce qui concerne l'accès aux services externes, il offre une connectivité  à des services comme des bases de données, des services de messagerie, des systèmes de stockage et encore plus via Amazon VPC(Virtual Private Cloud) et AWS Direct Connect.
En matière de développement durable, AWS ne fait pas exception. Il s'y attèle  à la réduction de son empreinte carbone par l'utilisation des énergie renouvelable pour alimenter ses Data Center. Il encourage ces client via des programmes de recyclage de matériels. A cela s'ajoutes pleins de formation presque gratuite pour acquérir plus de compétences.

