# Mail:
Loïc Dero
HE201912

Le serveur mail est divisé en deux services : `postfix` et `dovecot`. Les fichiers de configuration de chaque service se trouvent dans leurs dossiers respectifs. Nous avons également mis en place des logs pour que chaque services puissent avoir des traces de ce qui se passe et ainsi avoir plus facile à troubleshooter en cas en panne, ces logs sont dans les dossiers `/var/log/postfix.log` et `/var/log/dovecot.log`.

## Configurations : 
- Pour **Postfix** : le fichier de config `main.cf` se trouve dans `/etc/postfix, il est placé là grâce au dockerfile. 
- Pour **Dovecot** : le fichier de config `dovecot.conf` se trouve dans `/etc/dovecot`, lui aussi est placé là par le dockerfile. 

Le dockerfile installe également des outils tel que `net-tools`, `nano`, `nmap` et surtout pour pour l'envois et la réception des mail : `telnet`.

## Commandes à connaitre : 
- Pour installer postfix : `apt-get install postfix`
- Pour installer dovecot: `apt-get install dovecot-imapd`, `apt-get install dovecot-pop3d`, `apt-get install dovecot-core`
- Pour connaitre le statut de postfix : `postfix status`
- Pour connaitre le statut de dovecot: `service dovecot status`
- Pour lancer le service postfix : `postfix start`
- Pour lancer le service dovecot: `service dovecot start`
- Pour arrêter le service postfix : `postfix stop`
- Pour arrêter le service dovecot: `service dovecot stop`
- Pour ajouter un utilisateur : `adduser [Monsieur_Noel]`
- Pour supprimer un utilisateur : `userdel -f [Monsieur_Noel]`

## Envois de mail : 
Les envois se font actuellement par `telnet` comme vu installé au dessus, mais cela n'empêche pas l'installation et l'utilisation de `mutt` à l'avenir...
### Telnet : 
Voici comment on envois un mail via `telnet` : 

**/!\ Le destinataire doit au préalablement avoir été créé en tant qu'utilisateur !**
```
MAIL FROM: [expéditeur]
RCPT TO: [destinataire]
DATA
[MESSAGE D'AMOUR POUR MONSIEUR NOEL]
.
quit
```
Le mail est alors envoyé grâce à postfix grâce au protocole SMTP et alors Dovecot le reçoit grâce aux protocoles IMAP et POP3.
Docevot créé un fichier au nom de l'utilisateur qui l'a reçut et place ce fichier dans `/var/mail/[destinataire].txt`

## Maintenance : 
Afin de maintenir les services et le bon fonctionnement du server mail, il est important de régulièrement faire des mises à jour.
Pour faire des mises à jour sur les services, rien de plus simple : 
- Vous devez arrêter les services si ils sont allumé : `postfix stop` et `service dovecot stop`.
- Vous devez faire les mettre à jour ainsi que la version `apt-get` : `apt-get update`, `` et `apt-get postfix`.
- Ensuite vous pouvez redémarrer vos services : `postfix start` et `service dovecot start`.
 
***

# DNS : 

Le service DNS interne (SOA) est décomposé de la façon suivante :     
- rfgrstf
## Configurations : 
## Commandes à connaitre : 
## Maintenance :  
***


# WEB : 
