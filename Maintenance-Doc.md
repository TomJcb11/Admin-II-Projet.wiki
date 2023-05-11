# Mail:

Le serveur mail est divisé en deux services : `postfix` et `dovecot`. Les fichiers de configuration de chaque service se trouvent dans leurs dossiers respectifs.

## Gestion des nouveaux utilisateurs:

Pour ajouter de nouveaux utilisateurs et leur donner accès à leur boîte mail, vous pouvez utiliser la commande `adduser` sur le conteneur du serveur mail. N'oubliez pas de définir un mot de passe pour l'utilisateur à l'aide de la commande `passwd`.

(De même, lorsqu'un employé quitte l'entreprise, il est important de supprimer ses données d'authentification pour l'empêcher d'envoyer des spams avec l'adresse e-mail de l'entreprise.)

## Postfix:

Postfix enregistre tous les échecs et succès de livraison dans un fichier journal, généralement `/var/log/maillog` ou `/var/log/mail`. Le chemin exact est défini dans le fichier `/etc/syslog.conf`.

Si Postfix ne reçoit ni n'envoie de messages, la première étape consiste à rechercher les erreurs qui indiquent un fonctionnement anormal de Postfix en utilisant la commande :



# DNS : 

# WEB : 