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

La mise en place de DNSSEC (Domain Name System Security Extensions) consiste en plusieurs étapes. Voici les étapes principales :

1. Génération des clés cryptographiques : Vous devez générer une paire de clés cryptographiques, une clé de signature de zone (KSK) et une clé de signature de données (ZSK). La clé KSK est utilisée pour signer la clé ZSK. Ces clés sont utilisées pour sécuriser les enregistrements DNS.

2. Configuration du serveur DNS : Vous devez configurer votre serveur DNS pour prendre en charge DNSSEC. Dans l'exemple fourni, la configuration du serveur BIND (Berkeley Internet Name Domain) est montrée. La directive "dnssec-validation yes;" indique que la validation DNSSEC est activée.

3. Signature de la zone DNS : Une fois les clés générées et le serveur DNS configuré, vous devez signer la zone DNS. Cela implique de signer chaque enregistrement de la zone avec la clé ZSK. Dans l'exemple donné, le fichier de zone "m1-2.ephec-ti.be.signed" contient la zone DNS signée.

4. Publication des clés DNSSEC : Les clés KSK et ZSK générées doivent être publiées dans la zone DNS. Cela se fait en ajoutant des enregistrements DNSKEY correspondants à la zone. Dans l'exemple, les enregistrements DNSKEY sont présents dans la zone "m1-2.ephec-ti.be".

5. Ajout des enregistrements RRSIG : Les enregistrements RRSIG sont ajoutés à la zone pour signer numériquement les enregistrements DNS. Ces enregistrements sont créés en utilisant la clé ZSK et sont inclus dans la zone DNS. Dans l'exemple, vous pouvez voir les enregistrements RRSIG pour les enregistrements SOA, NS, MX et TXT.

6. Vérification de la configuration DNSSEC : Une fois les étapes précédentes effectuées, vous pouvez vérifier la configuration DNSSEC à l'aide d'outils de vérification disponibles. Ces outils vérifient si la zone est correctement signée et si les enregistrements DNSSEC sont correctement configurés.

Il est important de noter que la configuration spécifique de DNSSEC peut varier en fonction du serveur DNS utilisé et des outils disponibles. Les étapes ci-dessus fournissent une vue d'ensemble générale du processus de mise en place de DNSSEC.


## (ajout d'Access Control List ACL ) 

à voir si possible dans les délais



