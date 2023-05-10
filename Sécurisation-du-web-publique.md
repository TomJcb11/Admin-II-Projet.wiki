# Risques de sécurité et contre-mesures

## Man in the middle
L'attaque se produit quand un attaquant arrive à se positionner comme relai entre le serveur et le client. À partir de ce moment l'attaquant peut récolter toutes les données échangées et même les altérées. Pour prévenir de cette attaque on peut mettre en place le protocole HTTPS qui permet d'avoir une authentification et un chiffrement des données échangées entre le serveur et le client.

## Attaque DDos
Une attaque DDos vise à ralentir voir stopper un service en le submergeant de requêtes. Cette attaque a bien évidemment un grand impacte pour l'entreprise car elle peut stopper son activité pendant un temps.

## Injection SQL
Les injection SQL sont des attaques très courantes et qui peuvent être destructrice si elles ne sont pas contrées. Heureusement il est relativement facile de s'en protéger grâce à des fonctions php comme prepare() et bind_param().

## Infos sur la base de données
Les mots de passes de notre base de données ne peuvent pas être mis sur github. Pour éviter cela on peut utiliser les docker secrets.
Base de données accéssible par Internet
Une attaque bruteforce sur la base de données pourrait compromettre les données de l'entreprise. C'est pourquoi il faut restreindre l'accès à la base de données le plus possible. On peut faire cela par la mise en place d'un firewall au niveau de la trusted zone, où se trouve la base de données.

