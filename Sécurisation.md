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
* configuraton d'un pare-feu
* création de mots de passe assez "fort" en utilisant des majuscules,des chiffre, une longueur suffisante (minimum 16 caractères), des caractères spéciaux. ATTENTION: éviter d'utiliser des mot de passe usuel et d'utiliser le même mot de passe pour plusieurs services.

###  connection d'un induvidu inconnu et malveillant

* Empêcher la connection au comptre root via ssh
* Configuration de l'authentification par clef

###  Mise à jour non éffectué

* mettre a jour régulièrement le vps

##  Choix des contre-mesures et justification. 

*

##  Identification des risques résiduels (non-couverts par des contre-mesures)


##  Contre-mesures mises en place

* Fail2ban
* authentification par clef ssh
* mot de passe à force haute (logueur:16,lettre + chiffre + caractère spéciaux)
* accès en root en ssh est désactivé (sshd_config)

Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.  

##  sources

* EuroVPS. (2022, 7 avril). 20 Ways to Secure Your Linux VPS so You Don’t Get Hacked. Consulté le 5 mai 2022, à l’adresse 
https://www.eurovps.com/blog/20-ways-to-secure-linux-vps/ 

* Unknown. (2019). What is a Brute Force Attack Definition, Types & How It Works. Fortinet. Consulté le 5 mai 2022, à l’adresse https://www.fortinet.com/resources/cyberglossary/brute-force-attack

* Bruno. (2018, 15 mars). fail2ban [Wiki ubuntu-fr]. Wiki Ubuntu. Consulté le 5 mai 2022, à l’adresse 
https://doc.ubuntu-fr.org/fail2ban

* Unknown. (2019a). Fail2ban. Fail2Ban. Consulté le 5 mai 2022, à l’adresse https://www.fail2ban.org/wiki/index.php/Main_Page
