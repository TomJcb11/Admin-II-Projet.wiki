Loïc Dero
HE201912

# 1. Quels sont les biens à protéger?
Dans le cas d'un service mail publique, les biens à protéger sont : 
- Les données personnel de l'utilisateur, c'est à dire : leurs adresses, mots de passes, noms...
- La confidentialité du contenu du mail, le mail et son contenu ne doivent pas être altéré, ni même intercepté entre l'envois et la réception du mail.
- La disponibilité du mail, le mail doit arrivé intacte au destinataire.

# 2. Quelles sont les menaces et risque associés ?
## Confidentialité : 
### Nous risquons : 
- L'espionnage de communication.
- Le vol d'informations sensible et personnelles.

## Intégrité : 
### Nous risquons : 
- La modification du contenu du mail entre l'envois et la réception.
- Usurpation d'identité.

## Disponibilité : 
### Nous risquons : 
- Une surcharge du service mail depuis une attaque par déni de service en ciblant le MTA.
- Une utilisation du MTA comme Open Relay pour spam, ce qui entrainerait un blacklistage de notre MTA.

# 3. Tableau récapitulatif : 

| Vulnérabilité | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ----------- | ------ | -------------------- | ------------- |
| Intrusion dans les fichiers de configuration des serveurs | Moyenne | Élevé | Élevé | Politiques de sécurité renforcées |
| Usurpation d'identité (spoofing) à l'envoi ou durant le transit | Faible | Élevé | Moyenne | Authentification renforcée |
| Espionnage des communications | Faible | Très élevé | Élevé | Chiffrement des données renforcé |
| Open Relay pour envoyer du spam et se faire blacklister | Faible | Élevé | Moyenne | Configuration appropriée du serveur de messagerie|
| DDOS | Faible | Très élevé | Élevé | Politiques de sécurité renforcées |

# 4. Identification des contres mesure à envisagé : 
### Utilisation d'un MSA pour chiffrer les mails lors de l'envoi :

 - Configurer un client de messagerie compatible avec le chiffrement, tel que GPG (GNU Privacy Guard) ou S/MIME.
 - Générer une paire de clés cryptographiques (clé publique et clé privée) pour l'expéditeur.
 - Importer la clé publique de chaque destinataire dans le client de messagerie.
 - Avant d'envoyer un mail, sélectionner les destinataires et chiffrer le message avec leurs clés publiques respectives.
 - Les destinataires pourront déchiffrer le message à l'aide de leur clé privée.

### Utilisation du protocole TLS pour chiffrer les communications entre deux serveurs mail :
 - Configurer les serveurs de messagerie pour prendre en charge le protocole TLS.
 - Générer ou obtenir un certificat SSL/TLS valide pour chaque serveur.
 - Configurer les serveurs pour utiliser ces certificats lors des connexions TLS.
 - Configurer les paramètres de sécurité appropriés pour préférer les connexions TLS et refuser les connexions non chiffrées.
 - Effectuer des tests réguliers pour vérifier que les connexions entre les serveurs sont correctement chiffrées.

### Mise en place des enregistrements SPF dans le DNS pour certifier l'identité de l'envoyeur du mail et éviter le spoofing :
 - Identifier les serveurs de messagerie autorisés à envoyer des courriers électroniques au nom de votre domaine.
 - Ajouter des enregistrements SPF (Sender Policy Framework) dans le DNS de votre domaine.
 - Spécifier les adresses IP ou les noms de domaine des serveurs de messagerie autorisés dans les enregistrements SPF.
 - Configurer les règles SPF de manière à indiquer que seuls les serveurs spécifiés sont autorisés à envoyer des courriers électroniques pour votre domaine.
 - Vérifier régulièrement les enregistrements SPF pour vous assurer qu'ils sont à jour et reflètent correctement les serveurs autorisés.

### Mise en place de filtrage anti-spam :
 - Configurer des règles de filtrage anti-spam sur les serveurs de messagerie.
 - Utiliser des techniques telles que la liste noire, la liste blanche, l'analyse heuristique et l'analyse des caractéristiques du message pour identifier les courriers indésirables.
 - Mettre en place des filtres basés sur des critères tels que les en-têtes de message, les adresses IP suspectes, les mots-clés fréquemment utilisés dans les spams, etc.
 - Mettre à jour régulièrement les filtres anti-spam pour tenir compte des nouvelles techniques de spamming.

### Sécurisation de la connexion avec les différents serveurs mail avec un certificat SSL/TLS :
 - Générer ou obtenir un certificat SSL/TLS valide pour le serveur de messagerie.
 - Configurer le serveur pour utiliser le certificat SSL/TLS lors des connexions sécurisées.
 - Configurer le serveur pour rediriger automatiquement les connexions HTTP vers des connexions HTTPS.
 - Effectuer des tests réguliers pour vérifier que les connexions avec le serveur de messagerie sont correctement sécurisées.

### Utilisation de signatures numériques pour garantir l'intégrité des messages et éviter la modification des données lors de la transmission :
 - Configurer un client de messagerie compatible avec les signatures numériques, tel que GPG (GNU Privacy Guard) ou S/MIME.
 - Générer une paire de clés cryptographiques (clé publique et clé privée) pour l'expéditeur.
 - Importer la clé publique de chaque destinataire dans le client de messagerie.
 - Avant d'envoyer un mail, utiliser la clé privée pour signer le message.
 - Les destinataires pourront vérifier la signature à l'aide de la clé publique de l'expéditeur et s'assurer de l'intégrité du message.

### Surveillance régulière des performances des serveurs de messagerie pour détecter les éventuelles attaques par déni de service et prendre les mesures nécessaires pour rétablir le service :
 - Mettre en place des outils de surveillance pour suivre l'utilisation des ressources des serveurs de messagerie, tels que la charge CPU, la mémoire, la bande passante, etc.
 - Configurer des alertes pour être averti en cas de dépassement de seuils prédéfinis.
 - Mettre en place des systèmes de sauvegarde réguliers pour prévenir la perte de données en cas d'attaque par déni de service.
 - Établir un plan d'intervention en cas d'attaque par déni de service, y compris des mesures pour réduire l'impact, bloquer les sources d'attaque et 
restaurer le service aussi rapidement que possible.

# 5. Mise en place des contre-mesures

# 6. ...
