# Schéma Woodytoys : 

* [Schéma Woodytoys](https://user-images.githubusercontent.com/114305455/226054391-1956bc95-2710-4f6a-9640-aac97a984e76.png)


## Description : 
Ce schéma représente le réseau de notre entreprise Woodytoys.

Tout d'abord, nous avons trois zones. La première est la DMZ qui comporte un serveur WEB avec l'adresse IP 172.16.1.1 qui communique sur les ports 80 avec les protocoles https et http. Ensuite, nous avons le serveur B2B avec l'adresse IP 172.16.1.2 qui communique sur le port 443 avec le protocole https. Enfin, nous avons le SOA interne avec l'adresse IP 172.16.1.3 qui communique sur le port 53 avec les protocoles TCP et UDP.

La deuxième zone est la zone interne, avec également un SOA interne avec l'adresse IP 172.16.0.1 et le port 53 pour les protocoles TCP et UDP. Il y a un serveur mail avec l'adresse IP 172.16.0.3, qui communique sur les ports 25 pour SMTP, 110 pour POP3 et 993 pour IMAP. Nous avons également un serveur WEB interne avec l'adresse IP 172.16.0.4 avec son port 80 ouvert pour les protocoles HTTP et HTTPS. Un DB est connecté à ce serveur sur le port 3036 en TCP. Enfin, un résolveur est également présent dans cette zone avec l'adresse IP 172.16.0.2 et son port 53 pour les protocoles TCP et UDP.

La dernière zone est un LAN d'adresse 192.168.0.0 avec les ordinateurs du personnel. Dedans, se trouvent le PC de l'atelier avec l'adresse 192.168.1.0, le PC du hangar avec l'adresse 192.168.2.0 et le PC du directeur avec l'adresse 192.168.3.0. Dans cette zone, il y a également un autre LAN d'adresse 192.168.3.0 avec le PC du comptable en 192.168.3.1, le PC du commercial en 192.168.3.2 et le PC du secrétaire en 192.168.3.3. Cette zone dispose également d'un réseau Wifi.

Ces trois zones sont directement connectées à internet et sont protégées par un pare-feu.
***

# Schéma d'infrastructure : 
* [InfraSchéma](https://user-images.githubusercontent.com/114305455/225926858-1a50dd8d-0450-45bd-b71c-baa2abc3c600.png)

## Description : 
La première zone est la DMZ, dans laquelle se trouvent un serveur SOA, un serveur WEB et un serveur B2B.

La deuxième zone est l'intranet, dans laquelle se trouvent le serveur Mail, le résolveur, le SOA interne et le serveur WEB directement connecté à une base de données.

La troisième zone est le LAN avec les ordinateurs habituels tels que le hangar, l'atelier et le directeur. Dans cette zone, il y a également une autre zone LAN avec tous les employés de l'entreprise tels que le comptable, le commercial et le secrétaire.

Ces trois zones sont connectées grâce à un switch de couche 3.