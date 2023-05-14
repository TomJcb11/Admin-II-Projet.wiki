# Mail:
Loïc Dero
HE201912

Le serveur mail est divisé en deux services : `postfix` et `dovecot`. Les fichiers de configuration de chaque service se trouvent dans leurs dossiers respectifs. Nous avons également mis en place des log pour que chaque services puissent avoir des traces de ce qui se passe et ainsi avoir plus facile à troubleshooter en cas en panne.

## Configurations : 
- Pour **Postfix** : le fichier de config `main.cf` se trouve dans `/etc/postfix, il est placé là grâce au dockerfile. 
- Pour **Dovecot** : le fichier de config `dovecot.conf` se trouve dans `/etc/dovecot`, lui aussi est placé là par le dockerfile. 

Le dockerfile installe également des outils tel que `net-tools`, `nano`, `nmap` et surtout pour pour l'envois et la réception des mail : `telnet`.

## Commandes à connaitre : 

***

# DNS : 

***

# WEB : 