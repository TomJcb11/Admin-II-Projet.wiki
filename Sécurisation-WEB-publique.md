> Loïc Dero
> HE201912
# 1. Quels sont les biens à protéger ?
Dans le cas de service web publique, les biens à protéger sont : 
- L'infrastructure : VM Azure, container  
- Service Web : application, base de données, API
- Les données : les données stocker niveau backend mais aussi les données transitant entre le client et le backend.
# 2. Quelles sont les menaces et risque associés ?
Il existent plusieurs attaques dont on doit se méfier, elles sont plus ou moins important et peuvent être plus ou moins critique pour notre entreprise et le bien de notre entreprise : 

- **interception des communications :** Les données transitant entre le client et le serveur n'étant pas chiffrer, peuvent être lues à l'interception. Ce qui représente une grosse faille de sécurité et peut compromettre la confidentialité des données.

- **Injections SQL :** Les injections SQL exploitent des vulnérabilités dans les requêtes SQL pour exécuter des commandes malveillantes. Cela peut permettre l'accès aux données, leur modification ou suppression, et l'exécution de commandes sur le système de base de données.

- **Attaque DDos :** Une attaque DDos vise à ralentir voir stopper un service en le submergeant de requêtes. Cette attaque a bien évidemment un grand impacte pour l'entreprise car elle peut stopper son activité pendant un temps.

- **Infos sur la base de données :** Les mots de passes de notre base de données ne peuvent pas être mis sur github. Pour éviter cela on peut utiliser les docker secrets. Base de données accéssible par Internet Une attaque bruteforce sur la base de données pourrait compromettre les données de l'entreprise. C'est pourquoi il faut restreindre l'accès à la base de données le plus possible. On peut faire cela par la mise en place d'un firewall au niveau de la trusted zone, où se trouve la base de données.

# 3. Tableau récapitulatif :

Menace | Probabilité | Impact | Estimation du risque | Zone d'impact | Contre-mesure
--- | -- | -- | -- | -- | ---
Man in the middle | Moyenne | Fort | Élevé | Site Web | HTTPS
Injections SQL | Moyen | Fort | Élevé | DB | Validation des entrées, paramétrage des requêtes SQL, WAF
Déni de service (DoS/DDoS) | Faible | Fort | Moyen | Site Web | Pare-feu, CDN, monitoring et alertes
Stockage non sécurisé des données | Moyenne | Fort | Moyen | DB | Encryption des données sensibles

# 4. Identification des contres mesure : 

 - **Man in the middle :**
     - Utilisez le protocole HTTPS pour chiffrer les communications entre le client et le serveur. Cela garantit que les données sont sécurisées et ne 
        peuvent pas être lues en cas d'interception.
     - Mettez en œuvre des certificats SSL/TLS valides sur votre serveur web pour établir une connexion sécurisée avec les clients. Utilisez des outils 
        tels que Certbot pour faciliter l'obtention et la gestion des certificats.

- **Injections SQL :**
     - Utilisez des requêtes préparées ou des procédures stockées pour interagir avec la base de données. Cela empêche les attaquants d'injecter du code 
       SQL malveillant en séparant les données des instructions SQL.
     - Validez et filtrez soigneusement toutes les entrées utilisateur pour éviter l'exécution de commandes SQL non autorisées. Utilisez des fonctions de 
       filtrage et d'échappement appropriées pour les données entrantes.

- **Attaque DDoS :**
     - Mettez en place des mécanismes de protection contre les attaques DDoS, tels que des pare-feu, des systèmes de détection d'intrusion (IDS) et des 
       services de mitigation DDoS.
     - Utilisez des services de CDN (Content Delivery Network) pour distribuer la charge du trafic et atténuer les attaques DDoS en redirigeant le trafic 
       vers des serveurs répartis géographiquement.

- **Sécurité de la base de données :**
     - Ne stockez pas les mots de passe de la base de données sur des plateformes ou des dépôts publics tels que GitHub. Utilisez des méthodes sécurisées 
       pour gérer les secrets, comme les Docker Secrets ou des outils de gestion des secrets dédiés.
     - Restreignez l'accès à la base de données en configurant des pare-feu et des listes de contrôle d'accès (ACL) pour autoriser uniquement les 
       connexions provenant des sources légitimes.
     - Appliquez des bonnes pratiques de sécurité, comme la mise à jour régulière du système de gestion de base de données, la limitation des privilèges 
       des utilisateurs, et la sauvegarde régulière et sécurisée des données.

# 5. Mise en place des contres mesures :

Nous avons finalement mis `HTTPS` en place il s'agit de la version sécurisé du protocole `HTTP` avec le chiffrement `SSL/TLS`(Secure Sockets Layer/Transport Layer Security) afin de protéger la communication entre le frontend et le serveur web.
`SSL` et `TLS` fonctionne via des certificats, c'est pourquoi nous déléguons cette gestion à `certbot` qui nous facilite l'automatisation de l'obtention et du renouvellement des certificats `SSL/TLS` gratuits de `Let's Encrypt.`
Cette mise en place renforce la sécurité de notre système et protège la confidentialité des données échangées.

# Bibliographie : 
- [How to Protect Against DDoS Attacks. (2022). Retrieved 3 May 2022 ](https://www.freecodecamp.org/news/protect-against-ddos-attacks/)
- [PHP mysqli prepare() Function. (2022). Retrieved 3 May 2022](https://www.w3schools.com/php/func_mysqli_prepare.asp)
- [How To Set Up a Firewall with UFW on Ubuntu 20.04 | DigitalOcean. (2022). Retrieved 3 May 2022](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04)
- [Tutorial - Enable HTTPS on Apache [ Step by step ]. (2022). Retrieved 3 May 2022](https://techexpert.tips/apache/enable-https-apache/)
- [How to enable HTTPS protocol with Apache 2 on Ubuntu 20.04. (2022). Retrieved 3 May 2022](https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx)
- [(2022). Retrieved 3 May 2022](https://www.youtube.com/watch?v=Ei-ah2ruEkM)
- [Certbot](https://certbot.eff.org/)