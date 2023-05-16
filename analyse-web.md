Louis Delbrouck HE202149
# Analyse du serveur Web
## 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service
Le client demande les fonctionnalités suivantes dans le cahier de charges:
* 3 sites hébergés sur un serveur Web
 1. Un portail Web public présentant ses produits (www.woodytoys.be)
 2. site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be)
 3. Site de gestion interne (ERP)
## 2. Identification des besoins techniques découlant de l'étape précédente
On devra donc héberger 3 sites dont deux qui auront besoin d'un accès à une base de données.

Les sites dynamiques se baseront sur les technologies PHP et Mysql.

Alors que le site statique sera simplement implémenté avec du HTML/CSS.


## 3. Identification des choix architecturaux à poser 

### Présentation des logiciels
- Apache est un service web gratuit très populaire, de nombreux site sont réalisé car il s'est imposé comme le plus populaire depuis sa création en 1995. De ce fait de nombreux exemples/tutos et documentations sont disponible.

- Nginx est de plus en plus populaire, en 2019 il est même passé devant Apache en terme de popularité. Il est considéré comme un des plus performants.

- Microsoft IIS est un service proposé par Microsoft, il est moins répandu que Apache ou Nginx. Il est tout aussi performant que ses concurrents mais contrairement à eux, son développement n'est pas open source et son utilisation est limité à Windows.

### Comparatifs des logiciels
Pour comparer les différentes solution, nous nous sommes basé sur trois critères principaux :

### Le Prix
C'est un critère qui est très important à prendre en compte, puisque les licences payantes peuvent rajouter des problème de budget pour le client.

### La performance
Cela tombe sous le sens, quand on met un site en ligne, on ne veut pas qu'il soit lent. Cependant bien que certaines solutions apportent une performance nettement supérieur à d'autre sur les benchmarks, dans notre cas les site web ne seront pas de taille suffisamment importante pour impacter la performance. C'est pourquoi ce critère n'est pas éliminatoire.

### Système d'exploitation
Ce critère est primordial. Car un service qui ne tournerait pas sur un système d'exploitation précis rendrait le choix de serveurs plus compliqué.

<!--StartFragment-->

Solution | Prix | Performance | Documentation | Système d'exploitation
-- | -- | -- | -- | --
Apache | Gratuit | Mauvaise performance en statique, meilleur en dynamique | Bonne documentation | Linux et Windows
NGINX | Gratuit | Très bonne performance | Bonne documentation | Linux et Windows
Microsoft IIS | Gratuit | Performances moyenne | documentation officielle par Microsoft | Uniquement Windows

<!--EndFragment-->


*[Benchmark ( Apache - NGINX )](https://hackr.io/blog/nginx-vs-apache)

**[Benchmark 2 ( Apache - NGINX )](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)

***[Benchmark 3 ( Microsoft IIS)](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)

### Arguments supplémentaires

- Apache et sa prise en charges de nombreux modules dont celui de PHP est dans ce projet un atout majeur car il rend l'implémentation de PHP plus simple, de plus l'utilisation de PHP est imposée. Nous permet aussi de faciliter l'injection de mysql grâce au PHP avec des lignes de commande très simple. 

- Nginx permet de gérer les requêtes bien plus rapidement que ses concurrents ce qui est un atout majeur dans une grande entreprise qui s'attend à de nombreuses visites.

## 4. Choix du logiciel
### Serveur Apache HTTPS
 
Après la comparaison des logiciels, nous pouvons éliminer Microsoft IIS car il n'est pas utilisable sous linux mais uniquement sous Windows.

Ensuite en délibérant entre Apache et NGINX, nous avons choisi d'utiliser Apache plutôt que NGINX. Bien que NGINX soit plus performant, nous avons opté pour Apache car il propose un module PHP facile à implémenter, qui est nécessaire pour nos besoins. De plus, Apache est préféré pour sa simplicité de configuration par rapport à NGINX, étant plus facile à installer et à configurer. Bien que NGINX dispose d'un reverse proxy intégré, après discussion, nous avons constaté qu'il existe également des solutions équivalentes chez Apache. Enfin, nous avons déjà utilisé Apache ce qui nous facilitera la tache pour les différents fichiers de configurations nécessaire pour lancer un serveur Web

## 5. Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.
### Pour installer la solution, voici les étapes qu'il faudra suivre :

* Vérifier la compatibilité du serveur avec les prérequis d'Apache
* Installer Apache sur la machine
* Configurer les différents fichiers responsable du bon fonctionnement du serveur Web
* Mettre en place HTTPS
* Déployer la configuration dans un container Docker sur la machine
* Configurer le backend en PHP pour la communication avec la DB en mysql
## Base de données

Nous sommes forcé d'utilisé mysql. Utilisant docker, nous n'avons pas énormément de choix d'implémentation différentes. une solution à été trouvée [ici](https://hub.docker.com/_/mysql)
## Bibliographie
* ChatGPT, [En ligne], https://chat.openai.com/chat, (Consulté le 10 mars 2023)
* Wikipedia, Serveur web, [En ligne], https://fr.wikipedia.org/wiki/Serveur_web, (Consulté le 10 mars 2023)
* Wikipedia, Apache HTTP Server, [En ligne], https://fr.wikipedia.org/wiki/Apache_HTTP_Server, (Consulté le 10 mars 2023)
* Wikipedia, NGINX, [En ligne], https://fr.wikipedia.org/wiki/NGINX, (Consulté le 10 mars 2023)
* Upguard, IIS vs Apache: Which is the Best Web Server, [En ligne], https://www.upguard.com/blog/iis-apache, (Consulté le 10 mars 2023)
* Apache, Conseils sur la sécurité, [En ligne], https://httpd.apache.org/docs/2.4/fr/misc/security_tips.html, (Consulté le 10 mars 2023)