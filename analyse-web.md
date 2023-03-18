## Analyse du serveur Web
### 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service
Le client demande les fonctionnalités suivantes dans le cahier de charges:
* 3 sites hébergés sur un serveur Web
 1. Un portail Web public présentant ses produits (www.woodytoys.be)
 2. site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be)
 3. Site de gestion interne (ERP)
### 2. Identification des besoins techniques découlant de l'étape précédente
On devra donc héberger 3 sites dont deux qui auront besoin d'un accès à une base de données.

Les sites dynamiques se baseront sur les technologies PHP et Mysql.

Alors que le site statique sera simplement implémenté avec du HTML/CSS.


### 3. Identification des choix architecturaux à poser 
### Descriptif des solutions possibles
* Apache : Le plus populaire, a été crée par la fondation Apache en 1995, il propose un serveur HTTP classique
* NGINX : Le plus performant, écrit par Igor Sysoev en 2004 , il propose un serveur Web en plus d'un reverse proxy


<!--StartFragment-->

CARACTERISQUES | APACHE | NGNIX
-- | -- | --
Fonction | serveur web <br>serveur Proxy | serveur web <br> serveur proxy <br> Email proxy <br> load-balancer
Système d'exploitation | toutes les plateformes unixwindows | toutes les plateformes unixwindows <br> IBM AIX HP-UX
Architecture logicielle | basé sur processus/thread | basé sur les évènements
Contenu web statiques | oui | oui
Contenu web dynamique | oui | non
HTTPS | oui | oui
Virtual hosting | oui | oui
Documentation | tres fournie | un peu moins fournie
Configuration | par repertoire via .htaccess | limitée

<!--EndFragment-->


*[Benchmark ( Apache - NGINX )](https://hackr.io/blog/nginx-vs-apache)

**[Benchmark 2 ( Apache - NGINX )](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)


### 4. Choix des solutions logicielles
#### Serveur Apache HTTPS

Après avoir effectué une analyse, nous avons choisi d'utiliser Apache plutôt que NGINX. Bien que NGINX soit plus performant, nous avons opté pour Apache car il propose un module PHP facile à implémenter, qui est nécessaire pour nos besoins. De plus, Apache est préféré pour sa simplicité de configuration par rapport à NGINX, étant plus facile à installer et à configurer. Bien que NGINX dispose d'un reverse proxy intégré, après discussion, nous avons constaté qu'il existe également des solutions équivalentes chez Apache. Enfin, nous avons déjà utilisé Apache ce qui nous facilitera la tache pour les différents fichiers de configurations nécessaire pour lancer un serveur Web
### 5. Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.
#### Pour installer la solution, voici les étapes qu'il faudra suivre :

* Vérifier la compatibilité du serveur avec les prérequis d'Apache
* Installer Apache sur la machine
* Configurer les différents fichiers responsable du bon fonctionnement du serveur Web
* Mettre en place HTTPS
* Déployer la configuration dans un container Docker sur la machine
* Configurer le backend en PHP pour la communication avec la DB
## Bibliographie
* ChatGPT, [En ligne], https://chat.openai.com/chat, (Consulté le 10 mars 2023)
* Wikipedia, Serveur web, [En ligne], https://fr.wikipedia.org/wiki/Serveur_web, (Consulté le 10 mars 2023)
* Wikipedia, Apache HTTP Server, [En ligne], https://fr.wikipedia.org/wiki/Apache_HTTP_Server, (Consulté le 10 mars 2023)
* Wikipedia, NGINX, [En ligne], https://fr.wikipedia.org/wiki/NGINX, (Consulté le 10 mars 2023)
* Apache, Conseils sur la sécurité, [En ligne], https://httpd.apache.org/docs/2.4/fr/misc/security_tips.html, (Consulté le 10 mars 2023)