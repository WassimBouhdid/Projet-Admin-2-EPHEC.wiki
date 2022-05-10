# Analyse du service Web

Responsable : Bouhdid Wassim

## Besoins techniques 

* Déploiement d'un serveur web qui permettra d'héberger un site vitrine présentant les produits de woodytoys (www.woodytoys.be)
* Déploiement d'un serveur web qui permettra d'héberger un site de vente enligne destiné au revendeurs (b2b.woodytoys.be)

## Identification et comparaison des solutions possibles

* Nginx
* Apache [CHOIX]

| Solution |gratuit ?	| vitesse site static	|  vitesse site dynamic 	|   traitement contenu dynamic (natif) ?	| ssl ?|
|---   |---	|---	|---	|---	|---	|
| Apache    |  V 	|   10770 req/s	[1]|   108 req/s [1]	|   V [1][2][3]	|   V [2]	|
|Nginx |  V 	|   20232 req/s [1]	|   108 req/s [1]	|   X [1][2][3]	|   V [2]	|



## Choix et justification d'une solution

Nous allons utiliser Apache. C'est un serveur web polyvalent qui permet nativement très bien le déploiement de sites statics et dynamiques. Contrairement à Nginx qui gère le static mais au niveau du dynamique il a besoin d'un processus externe(php-fpm). [1]

Le site b2b utilisant du PHP nous décidons alors de nous diriger vers apache.

Nginx est plus performant qu'apache pour ce qui est des sites dynamiques mais il est plus compliqué à configurer et utiliser car il ne gère pas ce genre de site . [1]

Les serveurs apache sont modulable, donc plus flexible et peuvent s'adaptés plus efficacement lorsqu'il y a besoin d'une personalisation en profondeur du serveur. [4]

## Schéma d'architecture

![](https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/images%20wiki/sch%C3%A9ma%20d'architecture%20final.PNG)

Dans mon schéma réseaux j'ai donc créer 4 zones. 

On a une DMZ et une zone intranet. La zone DMZ contiendra tout les services qui peuvent être accessible par l'extérieur. La zone Intranet contiendra tout les services  qui ne peuvent être accessibles que par l'intérieur.

Nous avons un serveurs web se trouvant dans la DMZ et un autre dans l'intranet. Celui dans la DMZ qui est le site vitrine (www.woodytoys.be) sera accessible a tous mais celui dans l'intranet (b2b.woodytoys.be) est seulement destiné au revendeur donc seulement accessible en interne.

Attention : Erreur retrouvé dans le schéma la zone sécurisée et la db quelle contient doit se trouvé du coté intranet lier au site dynamic b2b.

## Liste des tâches

- [ ] Installation Apache
- [ ] configuration du server pour le site virine www.woodytoys.be
- [ ] tester le site en allant a l'url www.MES-A1.ephec-ti.be
- [ ] configuration du server pour le site b2b  b2b.woodytoys.be
- [ ] installation MySQL
- [ ] configuration MySQL
- [ ] configuration de l'utilisation du php pour le backend du site b2b
- [ ] tester le site en allant a l'url b2b.MES-A1.ephec-ti.be
- [ ] Ajout d'un certificat ssl sur les deux sites

Sources:

* [1] Tremblay, J. (2020, 5 mai). Comparatif Apache vs Nginx 2020 Points Forts et Faibles. Lequel choisir. Tophebergeur Blog. https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:%7E:text=La%20principale%20diff%C3%A9rence%20entre%20Apache,requ%C3%AAtes%20pour%20un%20seul%20thread.
* [2] Wikipedia contributors. (2022b, avril 11). Comparison of web server software. Wikipedia. Consulté le 17 avril 2022, à l’adresse https://en.wikipedia.org/wiki/Comparison_of_web_server_software
* [3] Bali, K. (2021, 5 janvier). Apache Vs NGINX – Which Is The Best Web Server for You? ServerGuy.Com. Consulté le 25 avril 2022, à l’adresse https://serverguy.com/comparison/apache-vs-nginx/#:%7E:text=The%20main%20difference%20between%20Apache,multiple%20requests%20within%20one%20thread.
* [4] Rankin, T. (2021, 30 décembre). Nginx vs Apache : Which Is the Best Web Server? ThemeIsle Blog. Consulté le 25 avril 2022, à l’adresse https://themeisle.com/blog/nginx-vs-apache/