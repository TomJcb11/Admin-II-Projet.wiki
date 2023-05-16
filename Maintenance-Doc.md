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
- Vous devez faire les mettre à jour ainsi que la version `apt-get` : `apt-get update dovecot`, `` et `apt-get update postfix`.
- Ensuite vous pouvez redémarrer vos services : `postfix start` et `service dovecot start`.
 
***

# DNS : 
Thomas Jacob HE202166
Le service DNS interne (SOA) est décomposé de la façon suivante :     
### Le fichier de configuration named.conf propre au DNS 
- on définit l'option _directory_ qui spécifie où ce fichier de configuration va se trouver sur le serveur bind "/var/cache/bind" . 
- on empêche la récursion afin d'éviter des problèmes de sécurité, seul le résolveur est autorisé à effectuer de la récursion .
- on définit son paramètre _listen-on port 53_ car on veut simplement lui proposer du traffic DNS et rien d'autre .
- on définit son paramètre _allow-query_ à tous le réseau interne _172.16.0.0/16_
- on déclare toutes les zones que le DNS doit connaitre et dans quel fichier se trouvge les informations de ces dites zones . 
### le fichier de la zone forward _intranet.woodytoys_
- on définit ici des informations basiques tel que le raffraichissement en seconde , le time-to-live, ...
- on déclare pour chacun des services internes ( _soa_, _resolv_, _www_, _mail_) l'addresse ip qui leur est attribuée dans le réseau interne 
### le fichier de la zone  reverse _intranet.woodytoys_
- on définit ici des informations basiques tel que le raffraichissement en seconde , le time-to-live, ...
- on déclare pour chacunes des addresse ip le nom de domaine attribué au service dans le réseau interne ( _soa_, _resolv_, _www_, _mail_)
### le dockerfile 
- pour le fonctionnement normal d'un serveur SOA nous avons besoins d'ajouter les différents fichiers mentionnés plus haut de la manière suivante _COPY forward.intranet_soa /etc/bind/_  ce qui revient à dire prend à telle addresse le fichier nommé de cette facon 
- à l'intérieur du docker compose nous allons overwrite le fichier resolv.conf avec l'addresse ip du DNS de façon à ce que les requêtes passent par ce serveur 
- on expose le port 53 pour les protocole TCP et UDP qui sont les protocoles sur lesquels repose le DNS 
- on run la commande suivante _RUN apt-get install net-tools dnsutils nano -y _ ce qui nous permet d'ajoputer au serveur les commandes telles que dig que nous utiliserons par exemple pour tester l'efficacité du soa (DNS).

## Commandes à connaitre :  pour tester l'efficacité du serveur soa (DNS) nous pouvons procéder de plusieurs façons:
- _dig_  prend en paramètre un nom de domaine et nous renvoie des informations telles que 

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/113931682/8df2f054-d0be-48bc-b1dc-ab8da87f7290)

- _dig-x_  prend en paramètre une addresse ip et renvoie des informations telles que 

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/113931682/795a2a3b-1e79-4e14-8d59-661e915baf14)

- _nslookup_ sur une adresse

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/113931682/cdce561d-62a6-442a-8a2e-6fa329bf1762)

- _nslookup_ sur un nom de domaine

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/113931682/ad55cd8f-5dfc-48d9-bd56-b3f06326a742)

- _ping_



![image](https://github.com/TomJcb11/Admin-II-Projet/assets/113931682/47d6493e-70fc-45a3-9467-df2747767509)


## Maintenance :  
Afin de maintenir les services et le bon fonctionnement du server mail, il est important de régulièrement faire des mises à jour.
Pour faire des mises à jour sur les services, rien de plus simple : 
- Vous devez faire les mettre à jour ainsi que la version `apt-get` : `apt-get install net-tools dnsutils nano -y`
***


# WEB : 
Louis Delbrouck HE202149
Le service Web est composé en deux dossiers :
## ERP
### Ce dossier est décomposé en plusieurs fichiers : 
Un fichier <code> config </code> qui configure le site interne:

```
<VirtualHost *:80>
	ServerAdmin l.delbrouck@students.ephec.be
        ServerName intranet.woodytoys.be
	DocumentRoot /var/www/html
    

    <Directory  "/var/www/html">
        Options Indexes FollowSymLinks 
        AllowOverride all 
        allow from all
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost> 

```
Un fichier `www` qui configure l'affichage avec le php:

``` 
<!-- Page html de l'intranet -->

<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    
    <title>WoodyToys</title>
</head>
<body>
<div>
    <h3>Articles en ventes</h3>
<?php
$servername = "db";
$username = "admin";
$password = "root";
$dbname = "woodytoys_db";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Perform SQL query
$sql = "SELECT * FROM articles";
$result = $conn->query($sql);

// Print results
if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "Nom: " . $row["nom"] . " - Prix: " . $row["prix"] . "<br>";
    }
} else {
    echo "0 results";
}

$conn->close();
?>
</div>


</body>
</html>
```
Et pour finir le Dockerfile qui va installer tout ce qui est nécessaire au bon fonctionnement du conteneur web:
```
FROM php:7.4-apache

RUN apt-get update && apt-get upgrade -y
RUN apt-get install nano -y
RUN docker-php-ext-install mysqli pdo pdo_mysql

COPY ./www/index.php /var/www/html/index.php
COPY ./config/sites-available/local.conf /etc/apache2/sites-available/local.conf
COPY ./config/apache2.conf /etc/apache2/apache2.conf
COPY ./config/dir.conf /etc/apache2/mods-available/dir.conf

RUN a2ensite local.conf

EXPOSE 80/tcp

```



## BDD
### Ce dossier est décomposé en plusieurs fichiers : 
Un fichier `config` qui contient le fichier sql permettant de créer la base de Données
```
USE woodytoys_db;

CREATE TABLE `articles` (
  `nom` varchar(45) COLLATE utf8_unicode_ci DEFAULT NULL,
  `prix` int DEFAULT NULL
);


INSERT INTO `woodytoys_db`.`articles`
(`nom`,
`prix`)
VALUES
("table", 40),("chaise", 20),("cheval a bascule",150),("table de chevet",25),("armoire",45),("lit",100),("bureau",125);

GRANT ALL PRIVILEGES ON woodytoys_db.* TO 'admin';

```
Un fichier `Dockerfile`  qui va installer tout ce qui est nécessaire au bon fonctionnement du conteneur bdd:
```
FROM mysql:latest



ENV MYSQL_USER=admin
ENV MYSQL_PASSWORD=root
ENV MYSQL_DATABASE=woodytoys_db

COPY ./woodytoys_db/mysql.conf.d /etc/mysql/mysql.conf.d
COPY ./woodytoys_db/mysql.sql /docker-entrypoint-initdb.d/



EXPOSE 3306
```
## Commande à connaitre : pour tester le Web

- _links_ qui prend en paramètre un nom de domaine ou une adresse ip et nous renvoie le contenu de la page web

![image](https://github.com/TomJcb11/Admin-II-Projet/assets/114305455/df42c3b7-5440-43fc-acb2-1e8a037c6c09)

- _curl_ peut aussi fonctionner en prenant le nom de domaine et va renvoyer l'html

## Maintenance
### Ajouter un site web
- Ajouter un fichier de configuration VirtualHost dans `/etc/apache2/sites-available`
- Créer un dossier au nom du site dans `/var/www`
- Copier les fichier du site dans le dossier précédemment créé (dans /var/www)
- Relancer le service apache2 `service apache2 restart`
### Mise à jour
Afin de maintenir les services et le bon fonctionnement du server web, il est important de régulièrement faire des mises à jour.
Pour faire des mises à jour sur les services, rien de plus simple : 
- Vous devez faire les mettre à jour ainsi que la version `apt-get` : `apt-get install net-tools dnsutils nano -y`
***


