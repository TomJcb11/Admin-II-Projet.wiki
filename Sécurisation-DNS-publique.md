# 1. Quels sont les biens à protéger?

Les biens à protéger dans un service DNS peuvent inclure :
- Les fichiers de zone DNS
- les informations concernant les nom de domaines et les adresses ip 
- Les connexions réseau utilisées pour accéder au service DNS
- Les configurations du serveur DNS
- les permissions de solliciter le DNS (intégerer white- et black-list)
    
# 2. Tableau récapitulatif des menaces et de leur contre
   
| Vulnérabilité | Moyen d'exploitation | Fréquence | Impact | Contre-mesures |
| --- | --- | --- | --- | --- |
| Attaques par déni de service (DDoS) | Inondation de requêtes DNS | Élevée | Élevé (interruption complète du service DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion (**+ log**) |
| Attaques de phishing | Hameçonnage, redirection vers des sites malveillants | Moyenne à élevée | Moyen à élevé (divulgation d'informations d'identification, compromission de la zone DNS) | Utilisation de pare-feu et de logiciels de détection d'intrusion, utilisation de techniques d'authentification et d'autorisation |
| Vol ou compromission d'informations d'identification | se procurer l'accès au traffic grace à quelqun | Moyenne à élevée | Moyen à élevé (accès au service DNS) | Sensibiliser le personnel au caractère confidentiel et sécurisé du traffic DNS (p/ex ne pas ecrire ses mot de passe pro sur le porte du frigo) |
| Injection de requêtes DNS malveillantes | Spoofing d'adresses IP, utilisation de requêtes malveillantes, cache poisoning | Moyenne | Moyen (réponses DNS incorrectes, divulgation d'informations sur le serveur DNS) | Utilisation de signatures **DNSSEC** |
| Vulnérabilités du logiciel | Exploitation de vulnérabilités connues | Faible à élevée | Faible à élevé (dépend de la gravité de la vulnérabilité et de l'impact sur le serveur DNS) | Mises à jour régulières du logiciel du serveur DNS |

# 3. Moyens mis en place

## ajout d'un système de log ou journaux d'activités pour permettre de voir si on constate que trop de traffic indésirable

## ajout d'un DNSSEC pour crypter le message qui n'est pas déchifrable et donc pas altérable 

## (ajout d'Access Control List ACL ) 

à voir si possible dans les délais



