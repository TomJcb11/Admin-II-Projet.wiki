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

# Moyens mit en place
## Man in the middle
On a mit en place des certificats validés par Let's Encrypt.

Installer certbot grâce à la commande <code>apt install certbot</code>

## Attaque DDos
Pour se proteger des attaques DDos on pourrait se protéger au niveau du dns mais dans l'occurrence du web on pourrait utiliser un reverse proxy filtrant les requêtes vers notre serveur web.
## Injection SQL
Les instructions ajoutées ci-dessous permettent de formatter les données reçues pour éviter que SQL n'interprète un code donné par l'utilisateur.

<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>$sql = "INSERT INTO objet (nom, prix) VALUES (?,?)";      # Requête SQL
$stmt= $db-&gt;prepare($sql);
$stmt-&gt;bind_param("si", $nom, $prix);                     # "si" indique le type des variables dans l'ordre, string et integer
$stmt-&gt;execute();					  # Execute la requête SQL
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="$sql = &quot;INSERT INTO objet (nom, prix) VALUES (?,?)&quot;;      # Requête SQL
$stmt= $db->prepare($sql);
$stmt->bind_param(&quot;si&quot;, $nom, $prix);                     # &quot;si&quot; indique le type des variables dans l'ordre, string et integer
$stmt->execute();					  # Execute la requête SQL" tabindex="0" role="button" style="display: inherit;">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success m-2 d-none">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>

## Infos sur la base de données

- Possibilité de créer des fichiers textes contenant les mots de passe.
- Utiliser des secrets dans docker-compose en indiquant le chemin vers les fichiers txt.
- Supprimer les fichier textes.

## Mesure mise en place : 

Nous avons finalement mis `HTTPS` en place il s'agit de la version sécurisé du protocole `HTTP` avec le chiffrement `SSL/TLS`(Secure Sockets Layer/Transport Layer Security) afin de protéger la communication entre le frontend et le serveur web.
`SSL` et `TLS` fonctionne via des certificats, c'est pourquoi nous déléguons cette gestion à `certbot` qui nous facilite l'automatisation de l'obtention et du renouvellement des certificats `SSL/TLS` gratuits de `Let's Encrypt.`
Cette mise en place nous 


# Source
- [How to Protect Against DDoS Attacks. (2022). Retrieved 3 May 2022 ](https://www.freecodecamp.org/news/protect-against-ddos-attacks/)
- [PHP mysqli prepare() Function. (2022). Retrieved 3 May 2022](https://www.w3schools.com/php/func_mysqli_prepare.asp)
- [How To Set Up a Firewall with UFW on Ubuntu 20.04 | DigitalOcean. (2022). Retrieved 3 May 2022](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04)
- [Tutorial - Enable HTTPS on Apache [ Step by step ]. (2022). Retrieved 3 May 2022](https://techexpert.tips/apache/enable-https-apache/)
- [How to enable HTTPS protocol with Apache 2 on Ubuntu 20.04. (2022). Retrieved 3 May 2022](https://www.arubacloud.com/tutorial/how-to-enable-https-protocol-with-apache-2-on-ubuntu-20-04.aspx)
- [(2022). Retrieved 3 May 2022](https://www.youtube.com/watch?v=Ei-ah2ruEkM)
- [Certbot](https://certbot.eff.org/)
