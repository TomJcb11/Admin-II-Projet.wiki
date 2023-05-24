> Loïc Dero
> HE201912

# 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service : 
* Gestion des identités utilisateurs : chaque utilisateur doit pouvoir avoir une adresse mail avec un nom d'utilisateur et un mot de passe associé.
* Stockage des boîtes mails : chaque utilisateur doit avoir une boîte mail pour recevoir et envoyer des mails. Le stockage doit être suffisant pour satisfaire les besoins des utilisateurs.
* Sécurité des mails : les mails doivent être chiffrés, de l’envois à la réception. Il faut donc un protocole de sécurité.
* Accessibilité : les utilisateurs doivent pouvoir accéder à leur boîte mail depuis n'importe quel appareil connecté à Internet, à tout moment.
* Sauvegarde et restauration : les mails doivent être sauvegardés régulièrement pour éviter les pertes de données, et une procédure de restauration doit être mise en place en cas de besoin.

# 2. Identification des besoins techniques découlant de l'étape précédente : 
- Serveurs de messagerie : il faut déployer des serveurs de messagerie pour gérer l'envoi et la réception des mails. Un service pour l’envois et un autre pour la récupartion, le premier SMTP et le second POP3/IMAP. Ces serveurs doivent être configurés pour répondre aux besoins en matière de stockage, de sécurité et d'accessibilité.
- Stockage : il faut prévoir suffisamment d'espace de stockage pour les boîtes mails des utilisateurs, ainsi qu'un système de sauvegarde et de restauration pour éviter les pertes de données.
- Sécurité : il faut mettre en place des protocoles de sécurité  ainsi qu'un système de chiffrement pour les mails en transit et au repos.
- Authentification : il faut mettre en place un système d'authentification pour permettre aux utilisateurs de se connecter à leur boîte mail en toute sécurité.
- Accessibilité : il faut prévoir une interface web pour permettre aux utilisateurs d'accéder à leur boîte mail depuis n'importe quel appareil connecté à Internet.
- Gestion des identités : il faut mettre en place un système de gestion des identités pour créer et gérer les comptes utilisateurs.

# 3. Identification des choix architecturaux à poser :
- Choix de la plateforme : Nous devons faire attention au fait que le service accepte les adresses mail hébergé sur un serveur interne à l'entreprise. Nous devons donc en choisir un service qui accepte l'existence d'un client mail.
- Type d'infrastructure : L'infrastructure sera [cloud (voir l'analyse) ](https://github.com/TomJcb11/Admin-II-Projet/wiki/Analyse-de-l'infrastructure-cloud).
- sécurité : La sécurité globale du service sera sous la responsabilité du cloud. Ici dans ce service, nous nous occupons du chiffrement des mail, nous allons nous baser sur le ??hashage?? 

### Les différents candidats : 
**_Recherche d'un client mail :_**
| Client |Les avantages |Les inconvénients |Prix |Performances | Protocoles pris en charge. |
| - | -- |---|----|------|-------|
| Outlook | Support pour de nombreux protocoles, il s'intègre parfaitement avec d'autre outils de chez microsoft. | La licence est payante et ça peut être vite cher pour les petites entreprise. | Payant (7€/mois) | Moyenne mais fiable.| IMAP, POP, SMTP |
| Gmail | Grande capacité de stockage, il s'intègre avec le outils Google, gratuit de base. | Les limites de la gratuité sont vite arrivé. | Freemium. | Élevées. | IMAP, POP, SMTP |
| Mozilla Thunderbird | Open source et personnalisable. | La performance peut vite chuter avec la quantité de mail. | Gratuit. | Moyenne. | IMAP, POP, SMTP |
| Mailbird | Les intégrations sont faciles et nombreuses. | N'est pas basé sur le cloud et très limité dans la gratuité. | Freemium et Premium 3€/mois. | Moyenne.| IMAP, POP, SMTP |
| Apple Mail | Grande complémentarité avec les produits Apple. | Fonctionne uniquement sur les appareils Apple. | Gratuit si déjà client appel. | Moyenne basse.| IMAP, POP, SMTP |

**_Recherche d'un service_** : 
| Solution | Protocoles | Avantages | Inconvénients | Prix|
|-|--|---|----|-----|
|Postfix | SMTP, LMTP | Beaucoup utilisé, très bonne sécurité, beaucoup de documentation. | Utilise qu'un seul protocole (SMTP).| Open-source. |
|Sendmail | SMTP | Compatible avec beaucoup d'OS, stable et facie à configurer. | Vieux et faible en sécurité. | Open-source. |
|Docevot | POP3, IMAP | Haute performance et très sécurisé. | Configuration complexe et peu de documentation. | Open-source.|
|Exim | SMTP | Compatible avec beaucoup d'OS et facile à configurer. | Moins performant. | Open-source.|

#Comment allons nous stocker les mails ? fichier ? DB ?
#Comment gérer les utilisateurs ?

# 4. Choix des solutions logicielles : 
J'ai choisi de travailler avec Postfix et Dovecot pour les services mail.
- Postfix est la solution la plus logique à intégrer selon sa popularité et sa bonne sécurité. Ce sera notre MTA.
- Dovecot sera notre solution MDA parfaite qui viendra complémenter parfaitement Posfix ! 
- Mozzila Thunderbird sera notre client mail, simple gratuit et complet, il servira aux employés d'arriver à gérer leurs boîtes mail. 


# 5. Solution finale :

En conclusion, nous allons implémenter notre propre serveur mail à l'intérieur de l'entreprise Woodytoys et afin de se connecter à celui si, nous allons utilisé Mozzila Thunderbird comme client mail ainsi que Postfix et Dovecot comme service mail.



# Bilbiographie : 
- [GetApp](https://fr.getapp.be/), comparateur d'application pour entreprise, consulté le 08/03/2023.
- L'aide de [chatGPT](https://chat.openai.com/chat), utilisé sans arrêt pour cette analyse.
- Fiche d'[Outlook](https://fr.getapp.be/software/91380/microsoft-outlook) sur le site [GetApp](https://fr.getapp.be/), consulté le 08/03/2023.
- [Page d'achat sur le site de Microsoft](https://www.microsoft.com/fr-be/microsoft-365/p/outlook/CFQ7TTC0HLKQ?activetab=pivot:vued%E2%80%99ensembletab&ef_id=Cj0KCQiA6rCgBhDVARIsAK1kGPKKbIWZ6z4eIkegZ7PAb3d21TA6X_1Hbjl13G39V2IQuqha8jjis4gaAmx0EALw_wcB:G:s&OCID=AIDcmm409lj8ne_SEM_Cj0KCQiA6rCgBhDVARIsAK1kGPKKbIWZ6z4eIkegZ7PAb3d21TA6X_1Hbjl13G39V2IQuqha8jjis4gaAmx0EALw_wcB:G:s&lnkd=Google_O365SMB_Brand&gclid=Cj0KCQiA6rCgBhDVARIsAK1kGPKKbIWZ6z4eIkegZ7PAb3d21TA6X_1Hbjl13G39V2IQuqha8jjis4gaAmx0EALw_wcB)
- Fiche d'[Gmail](https://fr.getapp.be/software/91602/gmail) sur le site [GetApp](https://fr.getapp.be/), consulté le 08/03/2023.
- Page [Wikipédia](https://fr.wikipedia.org/wiki/Wikip%C3%A9dia:Accueil_principal) de [Gmail](https://fr.wikipedia.org/wiki/Gmail), consulté le 08/03/2023.
- Site officel de [Thunderbird](https://www.thunderbird.net/fr/features/), consulté le 08/03/2023.
- Page internet de comparaison de [Oultook et Thunderbird](https://www.outlooktransfer.com/fr/thunderbird-vs-outlook-complete-comparison/), consulté le 
- Page [Wikipédia](https://fr.wikipedia.org/wiki/Wikip%C3%A9dia:Accueil_principal) de [Appel Mail](https://fr.wikipedia.org/wiki/Mail_(Apple)), consulté le 08/03/2023.
- Page [Wikipédia](https://fr.wikipedia.org/wiki/Wikip%C3%A9dia:Accueil_principal) de [Postfix](https://fr.wikipedia.org/wiki/Postfix), consulté le 11/03/2023.
- Page [Wikipédia](https://fr.wikipedia.org/wiki/Wikip%C3%A9dia:Accueil_principal) de [Dovecot](https://fr.wikipedia.org/wiki/Dovecot), consulté le 11/03/2023.

