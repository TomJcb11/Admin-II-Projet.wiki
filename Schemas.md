# Schéma Woodytoys : 
![Schéma Woodytoys](https://user-images.githubusercontent.com/114305455/225925718-cf9e3919-be69-4097-a791-8bc84bf60e32.png)

## Description : 
Ce schéma représente notre réseau de l'entreprise Woodytoys.
Tout d'abord nous avons 3 zones. La première la DMZ qui comporte un serveur WEB qui porte l'adresse IP 172.16.1.1 qui communique sur le port 80 avec les protocoles https et http, ensuite, nous avec le serveur B2B qui porte l'adresse 172.16.1.2 qui communique sur le port 443 avec les protocole https, enfin, le SOA interne qui porte l'adresse 172.16.1.3 qui communique ave le port 53 avec les protocoles TCP et UDP. La deuxième zone est la zone interne, avec aussi un SOA qui lui est interne, avec 172.16.0.1 en adresse IP et son port 53 pour les protocoles TCP et UDP, un serveur mail qui porte l'adresse 172.16.0.3, qui communique avec les ports 25 pour SMTP, 110 pour POP3 et 993 pour IMAP, nous avons aussi un serveur WEB interne avec l'adresse IP 172.16.0.4 avec son port 80 ouvert pour les protocoles HTTP et HTTPS, un DB lui est connecté au port 3036 en TCP, enfin, un résolveur est également présent dans cette zone avec l'adresse IP 172.16.0.2 et son port 53 pour les protocoles TCP et UDP. Enfin la dernière zone est un LAN d'adresse 192.168.0.0 avec les ordinateurs du personnel, dedans ce trouve le PC de l'atelier avec son adresse 192.168.1.0, le PC du hangar avec son adresse 192.168.2.0 et le PC du directeur avec son adresse 192.168.3.0. Dans cette zone ce trouve aussi un au autre LAN d'adresse 192.168.3.0 avec le PC du comptable en 192.168.3.1, le PC du commercial en 192.168.3.2 et le PC du secrétaire 192.168.3.3. Cette zone dispose d'un réseau Wifi.

Ces 3 Zone sont directement connecté à internet et sont protégé par un firewall.
***

# Schéma d'infrastructure : 
![InfraSchéma](https://user-images.githubusercontent.com/114305455/225926858-1a50dd8d-0450-45bd-b71c-baa2abc3c600.png)

## Description : 
ici ce trouvera la description quand elle sera finie.