# Analyse de sécurité

##  Identification des risques

###  Brute Force

Les attaques via brute force sont des attaques de piratage qui sont utilisé afin de forcer les accès sécurisé par un mot de passe. Pour ce faire la méthode brute force conciste à réaliser de nombreuse tentative de conection avec des mots de passe différent jusqu'à arriver au bon.

###  connection d'un induvidu inconnu et malveillant

Une utilisateur malveillant accèdant au compte root possède les droit sur tout le système ce qui est biensur catastrophique.

###  Mise à jour non éffectué

Les mise à jour sont très importante pour reglé des faille de sécurité dans le système. Si on ne les fait pas alors ces failles persistes et des individus malintentionné pourrait en profiter. 

###  DDos

Une attaque DDoS est une attaque dans laquelle utilise un réseaux d'ordinateur infectés par un logiciels afin d'envoyer une grandes quantités de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

##  Contre-mesures contrant les risques identifiés

###  Brute Force

* configuration Fail2Ban
* configuraton d'un pare-feu iptables [5]
* création de mots de passe assez "fort" en utilisant des majuscules,des chiffre, une longueur suffisante (minimum 16 caractères), des caractères spéciaux. ATTENTION: éviter d'utiliser des mot de passe usuel et d'utiliser le même mot de passe pour plusieurs services.

###  connection d'un induvidu inconnu et malveillant

* Empêcher la connection au comptre root via ssh
* Configuration de l'authentification par clef

###  Mise à jour non éffectué

* mettre a jour régulièrement le vps

##  Choix des contre-mesures et justification. 

* [7] configuration Fail2Ban : Fail2Ban cherche des tentatives répétées de connexions et banni la source de ces connexions. Cela permet donc de nous protégé des assauts de bots qui essaye de se connecté à notre vps
* [5] configuraton d'un pare-feu iptables : Il s'agit  d'une interface en ligne de commande permettant de configurer netfilter. Netfilter est un module disponible sur toutes les distribution linux qui a une fonction pare-feu. Un pare feu est un outil réseaux permettant de contrôlé le trafic entran et sortant d'un réseaux et qui décide de bloquer ou de d'accepter certain trafic à l'aide de règle de sécurité.
* Authentification par clefs [8]
* mots de passe fort
* désactivation de l'accès root par ssh

##  Contre-mesures mises en place

###  Fail2ban [7]

installer Fail2ban

` sudo pat install fail2ban `

Lancer Fail2ban

`systemctl start fail2ban`

Nous devons ensuite aller modifier le fichier jail.local qui contient des paramètres de configurations de "jail" pour beaucoup de service. En scrollant un peut on peut appercevoir le service que l'ont doit configurer qui est le service sshd.On peut alors y ajouter la ligne suivante:

` enabled = true `

Pour terminer la configuration de Fail2Ban il nous reste plus qu'à relancer le service Fail2Ban avec la commande suivante : 

systemctl restart fail2ban

###  authentification par clef ssh [8]

sur windows on peut instaler l'outil puttygen qui permet de créer une paire de cléfs et sur Linux on peut utiliser la commande `ssh-keygen -t rsa`

Les clefs public doit être déposer dans le fichier ./ssh/authorized_keys

`ssh-rsa [cléf public]`

Si on utilise putty pour se connecté en SSH au vps on devra insérer la clef privée dans la catégorie : connection/SSH/auth

###  mot de passe à force haute (logueur:16,lettre + chiffre + caractère spéciaux)

Pour changer son mot de passe on peut utiliser : 

`passwd`

###  accès en root en ssh est désactivé (sshd_config) [9]

Pour empêchher l'accès en root via ssh on doit aller danc le fichier etc/ssh/sshd_config et changer le PermitRootLogin  en no.

`PermitRootLogin = no`

Relancer le service ssh

systemctl restart sshd

###  configuration d'un firewall via iptables [5]

On va surtout controler le trafic entrant.

par exemple dans le cas du vps qui contient le service dns et mail on accptera le trafic entrant du port 22 (afin de pouvoir se connecter en SSH),53 ( pour le protocole dns ) et 25 ( pour le protocole smtp )

la commande qui permet le trafic entrant ou sortant d'un port :
 
`iptables -A [FLUX] -p [tcp/udp] --dport [numéro de port] -j [ACCEPT/DROP]`

Après avoir configurer tout les trafics entrant qui seront accepté il faut refermer les autres entrée via la commande : 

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
