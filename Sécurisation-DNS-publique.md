# Les différents types de sécurisation d'un service DNS

## Il existe plusieurs méthodes pour sécuriser un service DNS (Domain Name System), notamment :

### La mise à jour régulière de votre logiciel DNS : Il est important de maintenir votre logiciel DNS à jour avec les derniers patch de sécurité pour éviter toute vulnérabilité connue.

###  La configuration des ACL (Access Control List) : Les ACL vous permettent de contrôler les adresses IP et les domaines autorisés à accéder à votre serveur DNS.
   
   * Sous forme de Whitelist : on stipule explicitement les addresses et/ou domaines autorisés.
   * Sous forme de Blacklist : on stipule explicitement les addresses et/ou domaines auxquels on empêche l'accès. 

###  La mise en place d'un pare-feu : Un pare-feu peut empêcher les attaques de type DDoS (Distributed Denial of Service) et les tentatives de piratage. (inhérent à microsft azure normalement)

### La mise en place du protocole DNSSEC (DNS Security Extensions) : DNSSEC permet de sécuriser les informations DNS en utilisant la cryptographie à clé publique.

###  La surveillance des journaux d'activité (logs) : 
Surveillez régulièrement les journaux d'activité de votre serveur DNS pour détecter toute activité suspecte ou anormale , en effet un grand volume de requêtes peut vouloir dire plusieurs choses : 
    
   * une tentative d'attaque DDoS 
   * une recherche sur une addresse ou un domaine couramment effectuée (intéressant à ajouter au cache s'il y en a un).


### La configuration du DNS cache : Un DNS cache peut aider à réduire la charge sur votre serveur DNS principal et peut également aider à atténuer les attaques de type DDoS.

### La séparation des services : il est primordial (ou dumoins plus sécurisé) de séparer les zones publiques des zones privées car elles sont sensées être indépendantes et donc n'ont pas besoin d'être liée. 

## Il est important de noter que la mise en place de plusieurs de ces mesures de sécurité est souvent nécessaire pour assurer une protection optimale de votre service DNS.