> Loïc Dero
> HE201912
# 1. Quels sont les biens à protéger ?
Dans le cas de service web publique, les biens à protéger sont : 
- L'infrastructure : VM Azure, container  
- Service Web : application, base de données, API
- Les données : les données stocker niveau backend mais aussi les données transitant entre le client et le backend.
# 2. Quelles sont les menaces et risque associés ?
Il existent plusieurs attaques dont on doit se méfier, elles sont plus ou moins important et peuvent être plus ou moins critique pour notre entreprise et le bien de notre entreprise : 

- **interception des communications :** Les données transitant entre le client et le serveur n'étant pas chiffrer, peuvent être lues à l'interception. Ce qui représente une grosse faille de sécurité et peut compromettre la confidentialité des données.

- **Injections SQL :** Les injections SQL exploitent des vulnérabilités dans les requêtes SQL pour exécuter des commandes malveillantes. Cela peut permettre l'accès aux données, leur modification ou suppression, et l'exécution de commandes sur le système de base de données.

- **Attaque DDos :** Une attaque DDos vise à ralentir voir stopper un service en le submergeant de requêtes. Cette attaque a bien évidemment un grand impacte pour l'entreprise car elle peut stopper son activité pendant un temps.

- **Infos sur la base de données :** Les mots de passes de notre base de données ne peuvent pas être mis sur github. Pour éviter cela on peut utiliser les docker secrets. Base de données accéssible par Internet Une attaque bruteforce sur la base de données pourrait compromettre les données de l'entreprise. C'est pourquoi il faut restreindre l'accès à la base de données le plus possible. On peut faire cela par la mise en place d'un firewall au niveau de la trusted zone, où se trouve la base de données.

# 3. Tableau récapitulatif :
Menace | Probabilité | Impact | Estimation du risque | Zone d'impact | Contre-mesure
--- | -- | -- | -- | -- | ---
Interception des communications | Moyenne | Fort | Élevé | Site Web | HTTPS
Injections SQL | Moyen | Fort | Élevé | DB | Validation des entrées, paramétrage des requêtes SQL, WAF
Déni de service (DoS/DDoS) | Faible | Fort | Moyen | Site Web | Pare-feu, CDN, monitoring et alertes
Stockage non sécurisé des données | Moyenne | Fort | Moyen | DB | Encryption des données sensibles

# 4. Identification des contres mesure : 

# 5. Choix des contre-mesures :

# 6. Mise en place des contres mesures :

# Bibliographie : 