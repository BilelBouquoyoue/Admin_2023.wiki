# Schéma Infrastructure
![image](https://github.com/BilelBouquoyoue/Admin_2023/assets/56070747/b42bd25d-38ca-417e-84e0-97c429c84c55)

Le schéma représente les différentes zones de notre infrastructure. 
Il y'a :
* la Zone interne avec le DNS utilisant le port 53 pour tcp udp, le WEB interne tournant sur le port 80 pour tcp et le mail interne.
* La Base de donnée dans une zone a part utilisée par le service web interne et le service web public. (port 3306)
* La DMZ contenant le WEB public, le SOA public et le MAIL public. 

Tous ces services tourne via des docker hébergé sur un vps.  