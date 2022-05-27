#  Identification des risques

## DNS Cache Poisoning et spoofing [1] [2] [4]

Le cache poisonning et spoofing permet à des hackers d'acheminer les utilisateurs souhaitant aller sur un site vers un faux site. 

Ce risque peut causer le fait que l'utilisateur ne sera pas correctement redirigé vers le bon site, mais aussi du phishing (récupération de données personnelles)si l'utilisateur interagit avec ce site frauduleux.

## Attaque par amplification DNS

les attaques par amplification DNS renforcent les attaques de déni de service distribuées (DDoS).

Une attaque DDoS est une attaque dans laquelle utilise un réseau d'ordinateurs infectés par un logiciel afin d'envoyer une grande quantité de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

Pour réaliser des attaques DDoS, on utilise un botnet, mais dans ce cas-là le botnet ne va pas prendre la victime directement pour cible, mais il va envoyer ses requêtes vers d'autres systèmes et services.
En répondant, ces systèmes et services vont envoyer du trafic encore plus important vers la victime.
La victime sera alors plus gravement touchée. 

## Attaque DDoS

Une attaque DDoS est une attaque dans laquelle utilise un réseau d'ordinateurs infectés par un logiciel afin d'envoyer une grande quantité de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

#  Contre-mesures contrant les risques identifiés [3] [4]

## Contre-mesures globale

* Mettre à jour régulièrement Bind

## DNS Cache Poisoning et spoofing

* Mettre à jour régulièrement le service et dans notre cas Bind9
* La diminution des TTL
* Suppression régulière des caches DNS
* Configuration de DNSSEC

## Attaque par amplification DNS

* Configuration d'un firewall permettant de reconnaitre les attaques DDoS
* Héberger le service sur plusieurs serveurs et faire du node balancing comme ça si un serveur est surchargé un autre peut prendre le relai (redondance)

## Attaque DDoS

* Filtrage anti-DDoS
* DNSSEC

#  Choix des contre-mesures et justification.

## Sécurisation des VPS

* Fail2ban [6]
* Authentification par clef ssh [7]
* Mettre à jour régulièrement le contenu du VPS

## sécurisation BIND9

### Dans le fichier named.conf

* Empêcher le transfert de zone

`allow-transfer { none; };`

* Empêcher la récursion

`allow-recursion { none; };
 recursion no;`

## Configuration DNSSEC [5]

1. Création de 2 clés grâce à dnssec-keygen:
` dnssec-keygen -a RSASHA256 -b 2048 -f KSK mes-a1.ephec-ti.be`

On peut renommer les fichiers généré en : 
* mes-a1.ephec-ti.ksk.key
* mes-a1.ephec-ti.ksk.private

`dnssec-keygen -a RSASHA256 -b 1280 mes-a1.ephec-ti.be`
On peut renommer les fichiers généré en : 
* mes-a1.ephec-ti.zsk.key
* mes-a1.ephec-ti.zsk.private

2. On active dnssec dans le fichier de configuration named.conf

`dnssec-enable yes;`

`dnssec-validation auto;`

3. on inclut les 2 fichiers .key qui ont été créé dans le fichier de zone mes-a1.ephec-ti.be

`$INCLUDE [nom de la clef ksk].key`
`$INCLUDE [nom de la clef zsk].key`

4. Signez la zone DNS

 `dnssec-signzone -o [nom de la zone] -N INCREMENT -t -k [clefksk] db.l2-5.ephec-ti.be [clefzsk]`

Cette commande va créer un fichier qui s'appellera "mes-a1.ephec-ti.be.signed".

5. Ajouter le fichier signé dans la configuration de zone dans le fichier named.conf

file “mes-a1.ephec-ti.be.signed”;

6. Test grâce à dns lookup tools avec l'option DNSKEY (https://mxtoolbox.com/SuperTool.aspx)

![](https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/images%20wiki/dnskey%20ok.PNG)

# Sources:

* Gérard, C. (2020, 19 mars). Les 3 attaques DNS les plus communes et comment les combattre - L' ; actualité cybersécurité, propriété intellectuelle et noms de domaine. L’actualité cybersécurité, propriété intellectuelle et noms de domaine. Consulté le 7 mai 2022, à l’adresse https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/#:%7E:text=L’empoisonnement%20DNS%20survient%20lorsque,la%20machine%20de%20chaque%20utilisateur.

* [1] A. (2021, 22 juin). Les principaux types d’attaques DNS et comment les empêcher. Informatique Mania. Consulté le 7 mai 2022, à l’adresse https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/

*  [2] DNS Spoofing : fonctionnement et protection. (2020, 12 octobre). IONOS Digitalguide. Consulté le 7 mai 2022, à l’adresse https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/

* [3] Lima, A. (2021, février). Types d’attaques DNS et tactiques de sécurité. Acervo Lima. Consulté le 7 mai 2022, à l’adresse https://fr.acervolima.com/types-d-attaques-dns-et-tactiques-de-securite/

* [4] https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-se%CC%81curisation.pdf

* [5] Hermoso, S. (2020, 4 février). How to : Deploying DNSSEC with BIND and Ubuntu Server. APNIC Blog. Consulté le 10 mai 2022, à l’adresse https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/

* [6] fail2ban [Wiki ubuntu-fr]. (2020, 25 mars). ubuntu. Consulté le 10 mai 2022, à l’adresse https://doc.ubuntu-fr.org/fail2ban

* [7] Saive, R. (2021, 30 décembre). Disable or Enable SSH Root Login and Limit SSH Access in Linux. Tecmint. Consulté le 10 mai 2022, à l’adresse https://www.tecmint.com/disable-or-enable-ssh-root-login-and-limit-ssh-access-in-linux/