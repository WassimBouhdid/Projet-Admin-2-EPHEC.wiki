# Analyse de sécurité

##  Identification des risques

###  Brute Force

Les attaques via brute force sont des attaques de piratage qui sont utilisé afin de forcer les accès sécurisés par un mot de passe. Pour ce faire, la méthode brute force consiste à réaliser de nombreuses tentative de connexion avec des mots de passe différent jusqu'à arriver au bon.

###  Connexion d'un individu inconnu et malveillant

Un utilisateur malveillant accédant au compte root possède les droit sur tout le système ce qui est bien sur catastrophique.

###  Mise à jour non effectué

Les mises à jour sont très importantes pour régler des failles de sécurité dans le système. Si on ne les fait pas alors ces failles persistes et des individus malintentionné pourrait en profiter. 

###  DDos

Une attaque DDoS est une attaque dans laquelle utilise un réseau d'ordinateurs infectés par un logiciel afin d'envoyer une grande quantité de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

##  Contre-mesures contrant les risques identifiés

###  Brute Force

* Configuration Fail2Ban
* Configuration d'un pare-feu iptables [5]
* création de mots de passe assez "fort" en utilisant des majuscules, des chiffre, une longueur suffisante (minimum 16 caractères), des caractères spéciaux. 
ATTENTION : éviter d'utiliser des mots de passe usuels et d'utiliser le même mot de passe pour plusieurs services.

###  Connection d'un individu inconnu et malveillant

* Empêcher la connexion au compte root via ssh
* Configuration de l'authentification par clef

###  Mise à jour non effectué

* Mettre à jour régulièrement le vps

##  Choix des contre-mesures et justification. 

* [7] Configuration Fail2Ban : Fail2Ban cherche des tentatives répétées de connexions et bannies la source de ces connexions. Cela permet donc de nous protéger des assauts de bots qui essayent de se connecter à notre vps
* [5] Configuration d'un pare-feu iptables : Il s'agit  d'une interface en ligne de commande permettant de configurer Netfilter. Netfilter est un module disponible sur toutes les distribution Linux qui a une fonction pare-feu. Un pare-feu est un outil réseaux permettant de contrôler le trafic entrant et sortant d'un réseau et qui décide de bloquer ou de d'accepter certains trafic à l'aide de règle de sécurité.
* Authentification par clefs [8]
* Mots de passe fort
* Désactivation de l'accès root par ssh

##  Contre-mesures mises en place

###  Fail2ban [7]

* Installer Fail2ban

` sudo apt install fail2ban `

* Lancer Fail2ban

` systemctl start fail2ban `

Nous devons ensuite aller modifier le fichier jail.local qui contient des paramètres de configurations de "jail" pour beaucoup de service. 

* Pour configurer le service ssh on doit trouver les lignes de configurations de ssh dans le fichier jail.conf et y ajouter la ligne suivante :
```
[sshd]

# To use more aggressive sshd modes set filter parameter "mode" in jail.local:
# normal (default), ddos, extra or aggressive (combines all).
# See "tests/files/logs/sshd" or "filter.d/sshd.conf" for usage example and details.
#mode   = normal
port    = ssh
enabled = true
logpath = %(sshd_log)s
backend = %(sshd_backend)s
```

* Pour le service Postfix : 

```
[postfix]
# To use another modes set filter parameter "mode" in jail.local:
enabled = true
mode    = more
port    = smtp,465,submission
logpath = %(postfix_log)s
backend = %(postfix_backend)s

```

* Pour le service apache : 

``` 
[apache-badbots]
# Ban hosts which agent identifies spammer robots crawling the web
# for email addresses. The mail outputs are buffered.
enabled = true
port     = http,https
logpath  = %(apache_access_log)s
bantime  = 48h
maxretry = 1
```

* Pour le service nginx : 

``` 
[nginx-botsearch]
enabled = true
port     = http,https
logpath  = %(nginx_error_log)s
maxretry = 2
```

* Pour le service dovecot: 

``` 
[apache-badbots]
# Ban hosts which agent identifies spammer robots crawling the web
# for email addresses. The mail outputs are buffered.
enabled = true
port     = http,https
logpath  = %(apache_access_log)s
bantime  = 48h
maxretry = 1

```

* Pour le service FTP: 

``` 
[proftpd]

enabled = true
port     = ftp,ftp-data,ftps,ftps-data
logpath  = %(proftpd_log)s
backend  = %(proftpd_backend)s

```
* Pour le service Asterisk: 

```
[asterisk]

enabled = true
port     = 5060,5061
action   = %(banaction)s[name=%(__name__)s-tcp, port="%(port)s", protocol="tcp", chain="%(chain)s", actname=%(banact$
           %(banaction)s[name=%(__name__)s-udp, port="%(port)s", protocol="udp", chain="%(chain)s", actname=%(banact$
           %(mta)s-whois[name=%(__name__)s, dest="%(destemail)s"]
logpath  = /var/log/asterisk/messages
maxretry = 10

```

Pour terminer la configuration de Fail2Ban, il nous reste plus qu'à relancer le service Fail2Ban avec la commande suivante : 

`systemctl restart fail2ban`

###  authentification par clef ssh [8]

Sur Windows, on peut installer l'outil Puttygen qui permet de créer une paire de clefs et sur Linux, on peut utiliser la commande `ssh-keygen -t rsa`

Les clefs public doivent être déposées dans le fichier ./ssh/authorized_keys

`ssh-rsa [cléf public]`

Si on utilise PuTTY pour se connecter en SSH au vps on devra insérer la clef privée dans la catégorie : connection/SSH/auth

###  Mot de passe à force haute (longueur: 16, lettre + chiffre + caractères spéciaux)

Pour changer son mot de passe, on peut utiliser : 

`passwd`

###  Accès en root en ssh est désactivé (sshd_config) [9]

Pour empêcher l'accès en root via ssh on doit aller dans le fichier etc/ssh/sshd_config et changer le PermitRootLogin  en no.

`PermitRootLogin = no`

Relancer le service ssh

`systemctl restart sshd`

###  Configuration d'un firewall via iptables [5]

On va surtout contrôler le trafic entrant.

La commande qui permet le trafic entrant ou sortant d'un port :
 
`iptables -A [FLUX] -p [tcp/udp] --dport [numéro de port] -j [ACCEPT/DROP]`

Par exemple dans le cas du vps qui contient le service dns et mail on acceptera le trafic entrant du port 22 (afin de pouvoir se connecter en SSH), 53 (pour le protocole dns) et 25 (pour le protocole smtp)

```
iptables -A INPUT -p tcp --dport 22-j accept

iptables -A INPUT -p udp --dport 22-j accept

iptables -A INPUT -p tcp --dport 53 -j accept

iptables -A INPUT -p udp --dport 53 -j accept

iptables -A OUTPUT -p tcp --dport 53 -j accept

iptables -A OUTPUT -p udp --dport 53 -j accept

iptables -A INPUT -p tcp --dport 25-j accept

iptables -A INPUT -p udp --dport 25-j accept

iptables -A OUTPUT -p tcp --dport 25-j accept

iptables -A OUTPUT -p udp --dport 25-j accept
```

Après avoir configuré tout les trafics entrant qui seront accepté, il faut refermer les autres entrée via la commande : 

`iptables -P FORWARD DROP`

##  sources

* [1] EuroVPS. (2022, 7 avril). 20 Ways to Secure Your Linux VPS so You Don’t Get Hacked. Consulté le 5 mai 2022, à l’adresse 
https://www.eurovps.com/blog/20-ways-to-secure-linux-vps/ 

* [2] Unknown. (2019). What is a Brute Force Attack Definition, Types & How It Works. Fortinet. Consulté le 5 mai 2022, à l’adresse https://www.fortinet.com/resources/cyberglossary/brute-force-attack

* [3] Bruno. (2018, 15 mars). fail2ban [Wiki ubuntu-fr]. Wiki Ubuntu. Consulté le 5 mai 2022, à l’adresse 
https://doc.ubuntu-fr.org/fail2ban

* [4] Unknown. (2019a). Fail2ban. Fail2Ban. Consulté le 5 mai 2022, à l’adresse https://www.fail2ban.org/wiki/index.php/Main_Page

* [5] S., P. (2022, 11 mai). Iptables Tutorial – Securing Ubuntu VPS with Linux Firewall. Hostinger Tutorials. Consulté le 10 mai 2022, à l’adresse https://www.hostinger.com/tutorials/iptables-tutorial

* [6] Sécuriser un VPS. (2022, 5 mai). Documentation OVH. Consulté le 10 mai 2022, à l’adresse https://docs.ovh.com/fr/vps/conseils-securisation-vps/

* [7] fail2ban [Wiki ubuntu-fr]. (2020, 25 mars). ubuntu. Consulté le 10 mai 2022, à l’adresse https://doc.ubuntu-fr.org/fail2ban

* [8] Boucheron, B., & Ellingwood, J. (2021, 19 mars). Comment configurer une authentification par clé SSH sur un serveur Linux. DigitalOcean Community. Consulté le 10 mai 2022, à l’adresse https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server-fr

* [9] Saive, R. (2021, 30 décembre). Disable or Enable SSH Root Login and Limit SSH Access in Linux. Tecmint. Consulté le 10 mai 2022, à l’adresse https://www.tecmint.com/disable-or-enable-ssh-root-login-and-limit-ssh-access-in-linux/
