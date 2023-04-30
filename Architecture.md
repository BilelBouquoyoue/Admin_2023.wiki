# Schéma réseau
![schema_reseau_woodytoys (5)](https://user-images.githubusercontent.com/82592862/235355752-ff19d026-1f10-4192-bc85-235a595a2298.png)

| | _SOA public_ | _Web public_ | _Mail public_ | _SOA interne_ | _Web interne_ | _Mail interne_ | _Résolveur_ | _DB_ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Protocole** | DNS | HTTP + HTTPS | SMTPS | DNS | HTTP | SMTP + IMAP | DNS | MySQL |
| **Port** | 53 (UDP + TCP) | 80 (TCP) + 443 (TCP) | 587 (TCP) | 53 (UDP + TCP) | 80 (TCP) | 25 (TCP) + 143 (TCP) | 53 (UDP + TCP) | 3306 (TCP) |

# Explication 
Le réseau global de Woodytoys est 10.10.0.0/16. Il est divisé en sous-réseaux:
* 10.10.1.0/24 => la DMZ qui contient les services publics, et qui est accessible depuis internet.
* 10.10.2.0/24 => la trusted zone qui contient les services internes, et qui est accessible uniquement par les postes internes.
* 10.10.3.0/24 => est réservé pour la DB, et qui sera accessible au niveau des serveurs web interne et public pour le site ERP et le site B2B.
* 10.10.4.0/24 => est réservé pour la direction.
* 10.10.5.0/24 => est réservé pour les commerciaux.
* 10.10.6.0/24 => est réservé pour le secrétariat.
* 10.10.7.0/24 => est réservé pour les employés.