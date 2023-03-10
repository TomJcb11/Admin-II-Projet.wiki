# 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service : 
* Gestion des identités utilisateurs : chaque utilisateur doit pouvoir avoir une adresse mail avec un nom d'utilisateur et un mot de passe associé.
* Stockage des boîtes mails : chaque utilisateur doit avoir une boîte mail pour recevoir et envoyer des mails. Le stockage doit être suffisant pour satisfaire les besoins des utilisateurs.
* Sécurité des mails : les mails doivent être chiffrés, de l’envoie à la réception. Il faut donc un protocole de sécurité.
* Accessibilité : les utilisateurs doivent pouvoir accéder à leur boîte mail depuis n'importe quel appareil connecté à Internet, à tout moment.
* Sauvegarde et restauration : les mails doivent être sauvegardés régulièrement pour éviter les pertes de données, et une procédure de restauration doit être mise en place en cas de besoin.

# 2. Identification des besoins techniques découlant de l'étape précédente : 
- Serveurs de messagerie : il faut déployer des serveurs de messagerie pour gérer l'envoi et la réception des mails. Un service pour l’envoie et un autre pour la récupartion, le premier SMTP et le second POP3/IMAP. Ces serveurs doivent être configurés pour répondre aux besoins en matière de stockage, de sécurité et d'accessibilité.
- Stockage : il faut prévoir suffisamment d'espace de stockage pour les boîtes mails des utilisateurs, ainsi qu'un système de sauvegarde et de restauration pour éviter les pertes de données.
- Sécurité : il faut mettre en place des protocoles de sécurité  ainsi qu'un système de chiffrement pour les mails en transit et au repos.
- Authentification : il faut mettre en place un système d'authentification pour permettre aux utilisateurs de se connecter à leur boîte mail en toute sécurité.
- Accessibilité : il faut prévoir une interface web pour permettre aux utilisateurs d'accéder à leur boîte mail depuis n'importe quel appareil connecté à Internet.
- Gestion des identités : il faut mettre en place un système de gestion des identités pour créer et gérer les comptes utilisateurs.

# 3. Identification des choix architecturaux à poser :
- Choix de la plateforme : Nous devons faire attention au fait que le service accepte les adresses mail hébergé sur un serveur interne à l'entreprise. Nous devons donc en choisir un service qui accepte l'existence d'un client mail. (Outlook fonctionnerait bien si le cloud est fait un Azure, la synergie microsoft...)
- Type d'infrastructure : L'infrastructure sera [cloud (voir l'analyse) ](https://github.com/TomJcb11/Admin-II-Projet/wiki/Analyse-de-l'infrastructure-cloud).
- sécurité : La sécurité globale du service sera sous la responsabilité du cloud. Ici dans ce service, nous nous occupons du chiffrement des mail, nous allons nous baser sur le ??hashage?? 

### Les différents candidats : 
- **Microsoft Exchange :**
Microsoft Exchange permet les serveurs mail distant. Le protocole principal est Microsoft Exchange ActiveSync, qui permet aux appareils mobiles de synchroniser les mails. Exchange permet également de mettre en place des protocoles tel que IMAP et POP3 pour accorder l'accès aux clients de messageries. Exchange est compris dans tout les packs de Office 365, du plus petit (5.10€/mois) au plus grand (18.60€/mois) avec Azure compris dedans. Microsoft est une solution qui se base sur le cloud. Microsoft Exchange est recommandé pour toutes les entreprises, petite, moyenne ou grandes

- **Microsoft Outlook :**
Microsoft Outlook est un serveur client lié fortement à Exchange car microsoft le recommande de base. Tout comme Microsoft Exchange, Oultook est recommandé pour les entreprises peu importe la taille.

- **Zimbra : **
Zimbra est une solution open-source (donc gratuit). C'est une solution de serveur mail qui est permet plusieurs client mail tel que  Microsoft Outlook, Mozilla Thunderbird ou Apple Mail. Zimbra utilise les protocoles tel que SMTP, POP3 et IMAP ainsi que les protocoles de synchronisation ActiveSync et CalDAV/CardDAV.

- **ProtonMail :**
ProtonMail est une solution créé en Suisse par des scientifique du CERN et du MIT. Ce service est basé sur le chiffrement de bout en bout, c'est à dire que les messages sont chiffré depuis l'expéditeur jusqu'au destinataire
- **Gmail :**



# Bilbiographie : 
- [wikipédia pour Zimbra](https://fr.wikipedia.org/wiki/Zimbra)
- [Zimbra](https://fr.getapp.be/software/2050156/protonmail)
- [comparateur de technologie](https://fr.getapp.be/)
- [l'aide de chatGPT](https://chat.openai.com/chat)
- [Vidéo explicatif de Exchange](https://www.youtube.com/watch?v=t4iWkly1VmU)
- [vidéo explicatif de Zimbra](https://www.youtube.com/watch?v=fyE9g7TTVDg)

