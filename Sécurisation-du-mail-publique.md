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
- Utilisation d'un MSA afin de chiffrer les mails lors de l'envoi.
- Utilisation du protocole TLS afin de chiffrer les communications entre deux serveurs mail.
- Mettre des RECORDS SPF dans le DNS afin de certifier l'identité de l'envoyeur du mail et ainsi éviter les spoofing. 
- Mettre en place des filtrage anti-spam.
- Sécurisé la connexion avec les différents serveurs mail avec un certificat SSL/TLS.
- Utilisation de signatures numériques pour garantir l'intégrité des messages et éviter la modification des données lors de la transmission.
- Surveillance régulière des performances des serveurs de messagerie pour détecter les éventuelles attaques par déni de service et prendre les mesures nécessaires pour rétablir le service.

# 5. Mise en place des contre-mesures

# 6. ...


Loïc Dero
HE201912