# Besoins techniques

Notre client Woody toys a besoin du déploiement d'un DNS externe qui permettra de répondre aux requêtes de résolution internet externe sur des éléments du réseau qui peuvent être accessible par l'extérieur ( serveur WEB,VOIP, MAIL,...)

# Identification et comparaison des solutions possibles


## Descriptif des solutions possibles
- A. Bind9 [CHOIX]
- B. DNSmasq
- C. PowerDNS
- D. Unbound


## Comparatif

| Solution |gratuit [3]	|Recursion [1]	|  Authoritaire  [1]	|   DNSSEC [1]	|   Rôle [2]	| 
|---   |---	|---	|---	|---	|---	|
| Bind9    |  gratuit 	|   V	|   V	|   V	|SOA externe, SOA interne, Résolveur|
|DNSmasq |  gratuit 	|   X	|   +/-	|   V	|Résolveur seulement|
| PowerDNS|  gratuit 	|   V	|   V	|   V	|SOA interne, SOA externe|
| Unbound |   gratuit	|   V	|   +/-	|   V	| serveur dns récursif|


## Choix, descriptif précis et justification de la solution

Nous décidons donc après notre analyse d'utiliser Bind9.

* Permets la récursion et la création de serveur de nom autoritaire. [1]
* Permets la récursion et l'itération. [1]
* Bind9 permet d'utiliser DNSSEC qi est un renforcement de la sécurisation du DNS via une authentification par signatures numériques. [1] [3]
* fonctionnalité RRL : amélioration du protocole dns sur les serveurs autoritaire permettant de réduire les effet ddos sur les machines des clients. [3]
* Complets qui peuvent s'adapter à tout projet car peut-être utilisé comme SOA externe/interne et résolveur. [2] [3]
* peut-être configurer pour l'IPv6 si besoin est. [1] [3]

## schéma d'architecture

![](https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/images%20wiki/sch%C3%A9ma%20d'architecture%20final.PNG)

Dans mon schéma réseaux j'ai donc crée 4 zones. 

on retrouve DMZ qui contient tous les services qui seront accessibles à partir de l'extérieur. C'est dans cette zone que l'on pourra retrouver notre SOA externe. Il se trouve à cet emplacement car il doit être accessible par l'extérieur et gérer la zone  qui contiendra tous les autres services de la DMZ.

## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer Bind9
- [x] modification du fichier de configuration named.conf en y ajoutant les paramètres adéquat et une zone MES-A1
- [ ] Création du fichier de zone
- [ ] ajouter les RR de notres zones ( A, AAAA, CNAME, NS, MX, SRV )
- [ ] Lancer Bind9
- [ ] Tester la configuration via la commande dig @<ip d'un ns> <nom qu'on veut résoudre>
Exemple : dig @8.8.8.8 www.MES-A1.ephec-ti.be

## Source

* [1] Wikipedia contributors. (2022, 11 avril). Comparison of DNS server software. Wikipedia. https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software
* [2] TinyDNS.org. (2017, 18 septembre). Compare The Different DNS Servers : Which One Is Right For You ? | TinyDNS.org. TinyDNS. https://tinydns.org/compare-different-dns-servers/
* [3] Kibet Jhon. (2021, 22 septembre). Bind vs dnsmasq vs PowerDNS vs Unbound. Computingforgeeks. Consulté le 10 avril 2022, à l’adresse https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/

