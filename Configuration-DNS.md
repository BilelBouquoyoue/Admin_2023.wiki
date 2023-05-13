# Dockerfile content
# Utilise l'image Ubuntu 22.04 comme image de base
FROM ubuntu:22.04          

 # Définit une variable d'argument "DEBIAN_FRONTEND" qui sera utilisée pour désactiver les prompts interactifs pendant l'installation des paquets
ARG DEBIAN_FRONTEND=noninteractive 

# Met à jour la liste des paquets disponibles et met à jour les paquets existants sur l'image
RUN apt-get update && apt-get upgrade -y 
 
# Installe les paquets tzdata, net-tools, iputils-ping, dnsutils, curl et vim sur 
RUN apt-get install tzdata net-tools iputils-ping dnsutils curl vim -y  l'image

# Définit la variable d'environnement "TZ" avec la valeur "Europe/Brussels", ce qui définira le fuseau horaire par défaut du conteneur sur Bruxelles
ENV TZ="Europe/Brussels"  

# Installe le paquet bind9 sur l'image, qui est un serveur DNS populaire
RUN apt-get install bind9 -y  

# Crée un répertoire pour stocker les journaux de Bind
RUN mkdir -p /var/log/named/  

# Copie le fichier de configuration named.conf de l'hôte vers le répertoire /etc/bind/ de l'image
COPY ./named.conf /etc/bind/  

# Copie le fichier de zone woodytoys.lab.zone de l'hôte vers le répertoire /etc/bind/ de l'image
COPY ./woodytoys.lab.zone /etc/bind/  

 # Copie le fichier de zone inverse woodytoys.lab.reverse.zone de l'hôte vers le répertoire /etc/bind/ de l'image
COPY ./woodytoys.lab.reverse.zone /etc/bind/ 

# Définit la commande par défaut à exécuter lorsque le conteneur est démarré, qui est de lancer le serveur DNS bind en mode daemon avec le paramètre "-g" pour rester en arrière-plan et enregistrer les événements dans les journaux du système.
CMD [ "named", "-g" ]  
