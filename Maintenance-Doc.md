# Mail:
Loïc Dero
HE201912

Le serveur mail est divisé en deux services : `postfix` et `dovecot`. Les fichiers de configuration de chaque service se trouvent dans leurs dossiers respectifs.

## Gestion des nouveaux utilisateurs:

Pour ajouter de nouveaux utilisateurs et leur donner accès à leur boîte mail, vous pouvez utiliser la commande `adduser` sur le conteneur du serveur mail. N'oubliez pas de définir un mot de passe pour l'utilisateur à l'aide de la commande `passwd`.

(De même, lorsqu'un employé quitte l'entreprise, il est important de supprimer ses données d'authentification pour l'empêcher d'envoyer des spams avec l'adresse e-mail de l'entreprise.)

## Postfix: 

## Dovecot :

# DNS : 

# WEB : 