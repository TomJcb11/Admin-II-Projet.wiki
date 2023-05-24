> Loïc Dero
> HE201912

# 1. Quels sont les biens à protéger?
Dans le cas d'un service mail publique, les biens à protéger sont : 
- Les données personnel de l'utilisateur, c'est à dire : leurs adresses, mots de passes, noms...
- La confidentialité du contenu du mail, le mail et son contenu ne doivent pas être altéré, ni même intercepté entre l'envois et la réception du mail.
- La disponibilité du mail, le mail doit arrivé intacte au destinataire.

# 2. Quelles sont les menaces et risque associés ?
## Confidentialité : 
- L'espionnage de communication.
- Le vol d'informations sensible et personnelles.

## Intégrité : 
- La modification du contenu du mail entre l'envois et la réception.
- Usurpation d'identité.

## Disponibilité : 
- Une surcharge du service mail depuis une attaque par déni de service en ciblant le MTA.
- Une utilisation du MTA comme Open Relay pour spam, ce qui entrainerait un blacklistage de notre MTA.

## En gros: 

Nous devons nous protégé concrètement : 

- **Attaque man in the middle:** Cette attaques est la plus sensible car elle met en péril la sensibilité direct du message, car il est intercepté entre l'envois et la réception. une fois intercepté, l'attaquant peut soit lire le contenu du mail, soit modifier son contenu sans que les deux agents ne le sachent.

- **Attaques par déni de service (DoS) :** Ces attaques ont pour but de surcharger la cible d'un service de requête afin de le rendre indisponible. Ces attaques viennent souvent de l'extérieur, donc dans le cas du service mail, ce sont les MTA qui sont visés. 

- **Le Phishing :** Ces attaques, bien qu'elle n'en soit pas vraiment une, se base sur la naïveté des utilisateurs. Elle consiste à contacter des clients en se faisant passer pour une entreprise et ainsi récolter des informations personnelles sensibles, tel que : des mots de passes, des numéros de cartes de crédit, ...

- **Le Spam :** Cette pratique consiste à  l'envoie conséquent de mail non sollicité, qui pour la plus part, contiennent de la publicité, des offres ou du contenu frauduleux. 

# 3. Tableau récapitulatif : 

| Vulnérabilité | Probabilité | Impact | Estimation du risque | Contre-mesure |
| ------------- | ----------- | ------ | -------------------- | ------------- |
| Intrusion dans les fichiers de configuration des serveurs | Moyenne | Élevé | Élevé | Politiques de sécurité renforcées |
| Usurpation d'identité (spoofing) à l'envoi ou durant le transit | Faible | Élevé | Moyenne | Authentification renforcée |
| Espionnage des communications | Faible | Très élevé | Élevé | Chiffrement des données renforcé |
| Open Relay pour envoyer du spam et se faire blacklister | Faible | Élevé | Moyenne | Configuration appropriée du serveur de messagerie|
| DDOS | Faible | Très élevé | Élevé | Politiques de sécurité renforcées |

# 4. Identification des contres mesure : 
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

# 5. Choix des contre-mesures : 
- Pour contrer **les spams** nous allons mettre en place un filtre antispam pour bloquer les mails indésirables et possiblement mal intentionné.
- Pour contrer **les attaques man in the middle** nous allons mettre en place le cryptage TLS afin de rendre les communications impossible à écouter/falsifier.
- Pour contrer **le phishing** nous allons mettre en place des protocoles d'authentification tel que SPF ou DKIM pour renforcer la sécurité des e-mails.
- Pour contrer **les attaques DDOS** nous allons mettre en place un firewallbien configuré pour aider à filtrer le trafic afin de bloquer les paquets malveillants associés à une attaque DDOS. Nous pouvons également mettre en place une limitation de bande passante afin de limiter l'impacte de l'attaque si elle venait à tout de même déjouer le firewall 

# 6. Mise en place des contres mesures : 

- La première mesure mise en place est notre sécurisation de notre service mail est le protocole `DMARC` (Domain-based Message Authentication, Reporting, and Conformance), nous avons donc mis en place `SPF` (Sender Policy Framework) et `DKIM` (DomainKeys Identified Mail) qui servira à authentifier ou non les mails venant d'une l'entreprise ou non et ainsi éviter le phishing et l'usurpation commercial. Avec DMARC d'implémenté, nous diminuons donc les risques de spoofing, phishing, d'usurpation et d'arnaque en tout genre.

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/93133032/01894f25-6b40-4cab-b0d5-4d3b1b7a9906)


- le deuxième contre mesure mise en place est l'ajout de sécurité dans nos protocoles `IMAP` et `SMTP` grâce au protocole `TLS`  (Transport Layer Security). L'ajoute de TLS dans nos protocoles de communication de mail va donc ajouter de la sécurité niveau de la confidentialité des données étant donnée que `TLS` chiffre les mails de l'envoies jusqu'à la réception (de bout en bout), ce qui empêche la lecture d'un mail possiblement intercepté. Par la même occasion `TLS` permet aussi d'assurer l'intégrité du message étant donné qu'il n'est pas possible à modifier.
 

# Bibliographie : 

- Recherche de documtentation sur le protocle TLS sur le [site de Entrustsolution](https://www.entrustsolutions.be/fr/solutions-de-certificats/certificats-numeriques/?gad=1&gclid=CjwKCAjw36GjBhAkEiwAKwIWyU7W_FLE4I6WEHU7z9BFnSu9tgLm_94qSJsGlALjzfdn36Tju72-zhoCNxAQAvD_BwE#section-3), consulté le 15-05-23

- Recherche de documtentation sur le protocle TLS sur le [site de Sectigo](https://sectigo.com/ssl-certificates-tls/dv-domain-validation?utm_term=tsl%20certificate&utm_campaign=Sectigo%20Retail_SSL_EMEA&utm_source=adwords&utm_medium=ppc&hsa_acc=9165095309&hsa_cam=6549903306&hsa_grp=112346941670&hsa_ad=604189907472&hsa_src=g&hsa_tgt=kwd-400429832767&hsa_kw=tsl%20certificate&hsa_mt=p&hsa_net=adwords&hsa_ver=3&gclid=CjwKCAjw36GjBhAkEiwAKwIWya6tfgdlCJ71Vs9cr2ByKKPgNM3tTjMRlav_p7yu3WuHQOqqiiN9ZhoCp2MQAvD_BwE), consulté le 15-05-2023

-  Recherche de documtentation sur le protocle TLS sur le [site Zerossl](https://zerossl.com/go/?gclid=CjwKCAjw36GjBhAkEiwAKwIWyRTKqhdYyWS3CDLKAtl3g_y_EIrWXGeK_R7CMUZ9ah4_SHoRlXWhbRoClcsQAvD_BwE), consulté de le 15-05-2023

- Informations sur le [DMARC](https://fr.wikipedia.org/wiki/DMARC), consulté le 20-05-2023
- [DMARC](https://get.ondmarc.redsift.com/ondmarc-fr/?utm_source=google-c&utm_campaign=SAw_OnDMARC_Search_FR&utm_medium=ad&utm_content=DMARC_setup_France&utm_term=dmarc&gad=1&gclid=Cj0KCQjwyLGjBhDKARIsAFRNgW-2598EiNG16nR69SlHHUsFSCw7NP_piSNwkCojX714KM5UKrRinoUaAqI8EALw_wcB), consulté le 20-05-2023
- Recherche de [SPF](https://fr.wikipedia.org/wiki/Sender_Policy_Framework)
- Recherche sur [SPF](https://dmarcian.com/what-is-spf/)
