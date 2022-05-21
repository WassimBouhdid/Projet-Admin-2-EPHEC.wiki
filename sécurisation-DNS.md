#  Identification des risques

## DNS Cache Poisoning et spoofing

Le cache poisonning et spoofing permet à des hackers d'acheminer les utilisateurs souhaitant aller sur un site vers un faux site. 

Ce risque peut causer le fait que l'utilisateur ne sera pas correctement rediriger vers le bon site mais aussi du phishing ( récupération de données personnel )si l'utilisateur intéragit avec ce site frauduleux.

## Attaque par amplification DNS

les attaque par amplification DNS renforce les attaques de déni deservice distribuées(DDoS).

Une attaque DDoS est une attaque dans laquelle utilise un réseaux d'ordinateur infectés par un logiciels afin d'envoyer une grandes quantités de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

Pour réaliser des attaques DDoS on utilise un botnet mais dans ce cas la le botnet ne va pas prendre la victime directement pour cible mais il va envoyer ses requête vers d'autre systèmes et services.
En répondant, ces systèmes et services vont envoyer du trafic encore plus important vers la victime.
La victime sera alors plus gravement touchée. 

## Attaque DDoS

Une attaque DDoS est une attaque dans laquelle utilise un réseaux d'ordinateur infectés par un logiciels afin d'envoyer une grandes quantités de trafic vers une cible. Cela cause donc une surcharge et des ralentissements au niveau de la victime.

#  Contre-mesures contrant les risques identifiés

## contre-mesures global

* mettre à jour régulièrement Bind

## DNS Cache Poisoning et spoofing

* mettre à jour régulièrement le service et dans notre cas Bind9
* La diminution des TTL
* suppression régulière des caches DNS
*  configuration de DNSSEC

## Attaque par amplification DNS

* configuration d'un firewall permettant de reconnaitre les attaques DDoS
* hébergerle service sur plusieurs serveurs et faire du node balancing comme ça si un serveur est surchargé un autre peut prendre le relai (redondance)

## Attaque DDoS

* filtrage anti-DDoS
* DNSSEC

#  Choix des contre-mesures et justification.

## Sécurisation du VPS

* Fail2ban
* Authetification par clef ssh
* mettre à jour régulièrement le contenu du vps

## sécurisation BIND9

### dans le fichier named.conf

* empêcher le transfert de zone

`allow-transfer { none; };`
* empêcher la récursion

`allow-recursion { none; };
 recursion no;`

## Configuration DNSSEC

1. Création de 2 cléfs grâce à dnssec-keygen:
` dnssec-keygen -a RSASHA256 -b 2048 -f KSK mes-a1.ephec-ti.be

dnssec-keygen -a RSASHA256 -b 1280 mes-a1.ephec-ti.be`

2. On active dnssec dans le fichier de configuration named.conf

`
dnssec-enable yes;

dnssec-validation auto;
`

3. on inclue les 2 fichiers .key qui ont été créé dans le fichier de zone mes-a1.ephec-ti.be

$INCLUDE ....key

4. signez la zone dns

 `dnssec-signzone -o [nom de la zone] -N INCREMENT -t -k [clef1] db.l2-5.ephec-ti.be [clef2]`

5. ajouter le fichier signé dans la cofiguration de zone dans le fichier named.conf

file “mes-a1.ephec-ti.be.signed”;

#  Identification des risques résiduels (non-couverts par des contre-mesures)



# Sources:

* Gérard, C. (2020, 19 mars). Les 3 attaques DNS les plus communes et comment les combattre - L' ; actualité cybersécurité, propriété intellectuelle et noms de domaine. L’actualité cybersécurité, propriété intellectuelle et noms de domaine. Consulté le 7 mai 2022, à l’adresse https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/#:%7E:text=L’empoisonnement%20DNS%20survient%20lorsque,la%20machine%20de%20chaque%20utilisateur.

* A. (2021, 22 juin). Les principaux types d’attaques DNS et comment les empêcher. Informatique Mania. Consulté le 7 mai 2022, à l’adresse https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/

* DNS Spoofing : fonctionnement et protection. (2020, 12 octobre). IONOS Digitalguide. Consulté le 7 mai 2022, à l’adresse https://www.ionos.fr/digitalguide/serveur/securite/dns-spoofing/

* Lima, A. (2021, février). Types d’attaques DNS et tactiques de sécurité. Acervo Lima. Consulté le 7 mai 2022, à l’adresse https://fr.acervolima.com/types-d-attaques-dns-et-tactiques-de-securite/

* https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-se%CC%81curisation.pdf