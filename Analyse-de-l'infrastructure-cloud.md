# Admin 2 projet 
## Choix de l'infrastructure cloud
### 1. Identification des besoins fonctionnels pour l'hébergement des containers
* Hébergement distant des services sur le cloud . 
* Mise en place des services conteneurisé sur l’hébergement choisi
* Nous allons mettre en place un Pare-feu afin de protéger Notre site
### 2. Identification des besoins techniques découlant de l'étape précédente
* Un hébergeur cloud
* Un Pare-Feu suffisament efficace
### 3. Identification des choix architecturaux à poser

Il existe plusieurs architechtures de cloud computing que nous allons brièvement décrire ici:

* **Saas** ou _**S**oftware **a**s **a** **s**ervice_: Il s'agit d'un modèle où l'utilisateur accède à l'application depuis internet sans avoir à installer l'application. Le Saas fonctionne grâce à un système d’abonnement pour pouvoir utiliser l'application. Du fait que l'application est sur un serveur distant plutôt que sur la machine de l'utilisateur permet de conserver une version à jour la plupart du temps. P/ex Office [6]
* **Paas** ou _**P**lateform **a**s **a** **s**ervice_: Il s'agit d'un modèle où un fournisseur de service cloud met à disposition une plateforme de développement et d’exécution. > Dans un modèle PaaS, les développeurs peuvent créer et déployer des applications à l'aide des outils fournis par le fournisseur de services. La plateforme fournit un environnement de développement complet, y compris des langages de programmation, des bibliothèques, des outils de déploiement et des services de base de données.[7] P/ex Microsoft Azure
* **Iaas** ou _**I**nfrastructure **a**s **a** **s**ervice_: Il s'agit d'un modèle où un fournisseur de services cloud met à disposition des clients une infrastructure informatique à la demande. Dans un modèle IaaS, les clients louent des ressources informatiques telles que des serveurs, du stockage et des réseaux auprès du fournisseur de services cloud. Les clients peuvent utiliser ces ressources pour héberger des applications, des sites web, des bases de données et d'autres charges de travail. P/ex Amazon Web Service

   La différence entre Saas et Iaas est que le Saas fournit une infrastructure finie mais pas modulable tandis que Iaas fournit une infrastructure modulable mais il sera nécessaire d'en gérer tous les aspects. 

`En résumé, le modèle SaaS est un service de logiciel, tandis que le modèle IaaS est un service d'infrastructure. Dans le modèle SaaS, l'utilisateur final consomme directement l'application fournie, tandis que dans le modèle IaaS, les clients ont un contrôle plus granulaire sur l'infrastructure et doivent gérer les systèmes d'exploitation et les applications eux-mêmes.`[7]
### 4. Choix des solutions d'hébergement
| Hébergement Cloud |Modèle |Les + |Les -|Aspect Green-IT |Aspect Financier |Pourquoi celui-ci?|
| - | -- |---|----|------|-------|-------|
| Microsoft Azure | Paas/ Saas/ Iaas |+ieurs Services, Synergie avec les autres produits Microsoft,sécurité et conformité|+Couteux, +Complexe que ses concurrents|-----|GitHub Students Pack|Outil de qualité, viable dans le temps,|
| Digital Ocean | Iaas |Fiable, Économique , Performances élevées dus à des SSD, Possibilité de répartir la charge de travail sur plusieurs serveurs|Support technique limité, Limitation de l'infrastructure, Localisation limitée (pas en europe)|-------|GitHub Students Pack| Facile à utiliser, Fournit des outils pour automatiser le déploiement et la gestion d'applications |
| Heroku| Paas |Config et Maintenance automatique |Un peu plus cher que ses concurents, Pas de contrôle sur l’infrastructure sous-jacente|--|GitHub Students Pack|Facile à utiliser|
| Viaduc|Saas/Paas|Économie sur le refroidissement des serveurs, ok pour site web simple et ne nécessitent pas beaucoup de ressources|Pas adapté à des applications plus complexes ou les charges de travail à forte intensité de données.|Très orienté Green-IT|20€ /an|Réduire l’empreinte écologique et Réduire ses coûts

* Les différents candidats retenus
    1.  [Microsoft Azure](https://azure.microsoft.com/fr-fr/free/search/?&ef_id=CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE:G:s&OCID=AIDcmmbnk3rt9z_SEM_CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE:G:s&gclid=CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE) est une solution très complète (pas moins de 50 services). Tout d'abord car elle synergise bien avec le reste des produits Microsoft entre autre. Il propose au moins deux services intéressant à savoir **ACI**  pour _Azure Container Instances_ et **AKS** pour _Azure Kubernetes Service_.
Le premier étant un service de container sans serveur, il est intéressant pour une utilisation rapide et ponctuelle et sera plus destiné à un usage simple. Pour une charge de travail plus complexe le second (AKS) est plus intéressant, plus modulable et robuste semble plus adapté à notre utilisation.
Deplus il est compris dans le GitHub student developement pack (dans le cadre de ce projet c'est un avantage significatif).
    2.  [Viaduc](https://www.hebergeur.net/ecologie-green-it.html) est un hébergeur dit orienté Green-IT, c'est à dire qu'il oeuvre pour réduire  son empreinte écologique. Pour ce faire Viaduc met en oeuvre quelques méthodes comme l'usage de watercooling entre autre pour refroidir ses serveurs plutôt que d'utiliser une climatisation qui consommerait beaucoup d'énergie. Il propose aussi à ses clients de faires des économies.Point de vue Qualité / Prix, environ 20€ par an pour un nom de domaine woodytoys.be /.fr /....

         `En effet, il est estimé que si on baissait les consommations énergétiques des TIC (Technologies de l’Information et de la Communication) de 50 % en adoptant un comportement green IT, alors il y aurait une économie à l’échelle planétaire de 5,5 milliards de dollars.`[2]

        
 
* Justification du choix posé

    1. Ces deux candidats sont prometteurs car ils ont tous deux des apsects positifs comme le coté très **Green-IT de Viaduc** et le coté très **performant et évolutif d'Azure**. 

    2. **Azure** offre **plus de services** que son concurent deplus il propose de une **facturation** sur base de ce que l'on consomme plutôt qu'un prix fixe mensuel/annuel.

    3. Du point de vue **sécurité**  et **support-clientèle** Viaduc est également plus limité. Pour ces différentes raisons nous pensons que le service d'hébergment cloud d'azure est plus intéressant 

* Traduction du choix d'architecture en schéma réseau
### 5. Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de l'infrastructure.
### 6. Aspect Green IT
* Solutions nécessaire sans superflu (bon point pour azure car on ne paye que ce qu'on consomme)

L'idée de ne payer que pour l'équivalent de notre consommation (facuration proposée par Microsoft Azure) est une démarche intéressante
* Prendre en compte la source d'énergie (Serveur proche ? )

Microsoft Azure possède plusieurs site de serveurs implanté en Europe (France/Pays-Bas/Irlande/Hongrie/...) donc en choisissant un serveur géographiquement proche de chez nous, on participe à réduire le traffic et la consommation énergétique.

* Modèle de développement durable  (Serveur mutualisé ? )

L'hébergeur Azure propose le choix d'un hébergement dédié (seul sur le serveur) ou mutualisé (partager un serveur tou en étant isolé des autres).
Un hébergement dédié vous est exclusivement réservé et vous êtes donc parfaitement libre pour tous les choix significatifs (OS, Pare-Feu, Antivirus,....) tandis qu'un serveur mutualisé ne propose pas ces options par contre il est intéressant financièrement (généralement moins cher que l'autre version) et écologiquement (il vaut mieux regrouper sur une seule machine différentes applications plutôt que de consommer une faible puissance sur chaque machine).
L'objectif ici étant de réfléchir si possible à une solution un peu plus verte nous privilégieront un serveur mutualisé.


## Sources / Bibliographie
1.  [GitHub Students Pack](https://education.github.com/pack?sort=popularity&tag=Cloud) ,consulté le 9 Mars 2023
2. [Service d'hébergement cloud Viaduc](https://www.hebergeur.net/verifier-domaine.html?search=woodytoys) ,consulté le 9 Mars 2023
3.  [Service d'hébergement cloud Microsoft Azure](https://azure.microsoft.com/fr-fr/free/search/? &ef_id=CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE:G:s&OCID=AIDcmmbnk3rt9z_SEM_CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE:G:s&gclid=CjwKCAiAu5agBhBzEiwAdiR5tILRwPq62beseArDV7hcGvxeNT6WHc45zQYz_jNEBWlDKXGWXMvZshoC5doQAvD_BwE) ,consulté le 9 Mars 2023
4.  [Service d'hébergement cloud Heroku](https://www.heroku.com/) ,consulté le 9 Mars 2023
5.  [Service d'hébergement cloud Digital Ocean](https://www.digitalocean.com/go/cloud-hosting?utm_campaign=emea_brand_kw_en_cpc&utm_adgroup=digitalocean_droplet_exact&_keyword=digital%20ocean%20cloud&_device=c&_adposition=&utm_content=conversion&utm_medium=cpc&utm_source=google&gclid=CjwKCAiAu5agBhBzEiwAdiR5tOelxyPEwREDfG4UGCxHA3e13Y3SJQ9iEW3r9U8qAGzHz-HKa8-9bxoC9dsQAvD_BwE) ,consulté le 9 Mars 2023
6. [global techradar/ quest ce que le cloud computing](https://global.techradar.com/fr-fr/news/quest-ce-que-le-cloud-computing) ,consulté le 9 Mars 2023
7.  [Chat GPT Saas explained](https://chat.openai.com/chat/ae702fdc-3060-4e8c-963b-46c18565be39) ,consulté le 9 Mars 2023