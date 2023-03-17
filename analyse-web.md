## Analyse du serveur Web
### 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service
* L’objectif est de tester l’accès à la DB et les contrôles d’accès aux sites web.
### 2. Identification des besoins techniques découlant de l'étape précédente
Le client demande les fonctionnalités dans le cahier de charges:
* 3 sites hébergés sur un serveur Web
 1. Un portail Web public présentant ses produits (www.woodytoys.be)
 2. site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be)
 3. Site de gestion interne (ERP)
* Une DB pour contenir les données du site de vente

### 3. Identification des choix architecturaux à poser 
### Descriptif des solutions possibles
* Apache : Le plus populaire, a été crée par la fondation Apache en 1995, il propose un serveur HTTP classique
* NGINX : Le plus performant, écrit par Igor Sysoev en 2004 , il propose un serveur Web en plus d'un reverse proxy
* IIS : Serveur Web proposé par Microsoft en 1995 sous Windows NT 3.51

<!--StartFragment-->

CARACTERISQUES | APACHE | NGNIX
-- | -- | --
Fonction | serveur webserveur Proxy | serveur webserveur proxyEmail proxyload-balancer
systeme d'exploitation | toutes les plateformes unixwindows | toutes les plateforme linuxwindowsIBM AIX HP-UX
Architecture logicielle | basé sur processus/thread | basé sur les évènements
contenus web statiques | oui | oui
contenu web dynamique | oui | non
HTTPS | oui | oui
Virtual hosting | oui | oui
documentation | tres fournie | unpeu moins fournie
Configuration | par repertoire via .htaccess | limitée

<!--EndFragment-->

<!--StartFragment-->

Solution | Open Source | Système(s) d'exploitation | Flexibilité | Prix | Performance | Documentation
-- | -- | -- | -- | -- | -- | --
Apache | Oui | Unix et Windows | ****Modulaire | Gratuit | *Statique : Lent*Dynamique : Rapide | Très complète avec plein d'exemples
NGINX | Oui | Unix et Windows | ****Modulaire depuis NGINX version 1.11.5 | Gratuit | **Léger et très rapide | Complète
Microsoft IIS | Non | Windows | ****Modulaire depuis IIS 8 | Payant(License Windows)⁸ | ***Lent et pas optimisé | Insuffisante

<!--EndFragment-->
*[Benchmark ( Apache - NGINX )](https://hackr.io/blog/nginx-vs-apache)

**[Benchmark 2 ( Apache - NGINX )](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)

***[Benchmark ( Microsoft IIS )](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)

****Modulaire : Qui est fondé sur l'emploi du module. (Exemple : Architecture modulaire)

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
* [ChatGPT](https://chat.openai.com/chat)
* [Serveur Web](https://fr.wikipedia.org/wiki/Serveur_web)
* [Apache](https://fr.wikipedia.org/wiki/Apache_HTTP_Server)
* [NGINX](https://fr.wikipedia.org/wiki/NGINX)
* [Microsoft IIS](https://fr.wikipedia.org/wiki/Internet_Information_Services)
* [Apache Security tips](https://httpd.apache.org/docs/2.4/fr/misc/security_tips.html)