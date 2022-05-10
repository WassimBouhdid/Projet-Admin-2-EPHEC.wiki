# Analyse de sécurité

##  Identification des risques

###  Brute Force

Les attaques via brute force sont des attaques de piratage qui sont utilisé afin de forcer les accès sécurisé par un mot de passe. Pour ce faire la méthode brute force conciste à réaliser de nombreuse tentative de conection avec des mots de passe différent jusqu'à arriver au bon.

###  connection d'un induvidu inconnu et malveillant

Une utilisateur malveillant accèdant au compte root possède les droit sur tout le système ce qui est biensur catastrophique.

###  Mise à jour non éffectué

Les mise à jour sont très importante pour reglé des faille de sécurité dans le système. Si on ne les fait pas alors ces failles persistes et des individus malintentionné pourrait en profiter. 

###  DDos

##  Contre-mesures contrant les risques identifiés

###  Brute Force

###  connection d'un induvidu inconnu et malveillant

###  Mise à jour non éffectué

##  Choix des contre-mesures et justification. 

*

##  Identification des risques résiduels (non-couverts par des contre-mesures)


##  Contre-mesures mises en place

* Fail2ban
* authentification par clef ssh
* mot de passe à force haute (logueur:16,lettre + chiffre + caractère spéciaux)
* accès en root en ssh est désactivé (sshd_config)
* 

Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.  

##  sources

* EuroVPS. (2022, 7 avril). 20 Ways to Secure Your Linux VPS so You Don’t Get Hacked. Consulté le 5 mai 2022, à l’adresse 
https://www.eurovps.com/blog/20-ways-to-secure-linux-vps/ 

* Unknown. (2019). What is a Brute Force Attack ? | Definition, Types & How It Works. Fortinet. Consulté le 5 mai 2022, à l’adresse https://www.fortinet.com/resources/cyberglossary/brute-force-attack
