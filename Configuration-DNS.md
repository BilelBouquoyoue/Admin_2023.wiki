# Contenu du Dockerfile 

FROM ubuntu:22.04          # Utilise l'image Ubuntu 22.04 comme image de base

ARG DEBIAN_FRONTEND=noninteractive  # Définit une variable d'argument "DEBIAN_FRONTEND" qui sera utilisée pour désactiver les prompts interactifs pendant l'installation des paquets

RUN apt-get update && apt-get upgrade -y  # Met à jour la liste des paquets disponibles et met à jour les paquets existants sur l'image

RUN apt-get install tzdata net-tools iputils-ping dnsutils curl vim -y  # Installe les paquets tzdata, net-tools, iputils-ping, dnsutils, curl et vim sur l'image

ENV TZ="Europe/Brussels"  # Définit la variable d'environnement "TZ" avec la valeur "Europe/Brussels", ce qui définira le fuseau horaire par défaut du conteneur sur Bruxelles

RUN apt-get install bind9 -y  # Installe le paquet bind9 sur l'image, qui est un serveur DNS populaire

RUN mkdir -p /var/log/named/  # Crée un répertoire pour stocker les journaux de Bind

COPY ./named.conf /etc/bind/  # Copie le fichier de configuration named.conf de l'hôte vers le répertoire /etc/bind/ de l'image

COPY ./woodytoys.lab.zone /etc/bind/  # Copie le fichier de zone woodytoys.lab.zone de l'hôte vers le répertoire /etc/bind/ de l'image

COPY ./woodytoys.lab.reverse.zone /etc/bind/  # Copie le fichier de zone inverse woodytoys.lab.reverse.zone de l'hôte vers le répertoire /etc/bind/ de l'image

CMD [ "named", "-g" ]  # Définit la commande par défaut à exécuter lorsque le conteneur est démarré, qui est de lancer le serveur DNS bind en mode daemon avec le paramètre "-g" pour rester en arrière-plan et enregistrer les événements dans les journaux du système.

