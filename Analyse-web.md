# Analyse du service Web

Responsable : Bouhdid Wassim

## Besoins techniques 

* Déploiement d'un serveur web qui permettra d'héberger un site vitrine présentant les produits de woodytoys (www.woodytoys.be) et un site de vente réservé aux revendeurs.

## Identification et comparaison des solutions possibles

* Nginx
* Apache [CHOIX]

| Solution |gratuit ?	| vitesse static	|  vitesse dynamic 	|   traitement contenu dynamic ?	|
|---   |---	|---	|---	|---	|
| Apache    |  V 	|   10770 req/s	|   108 req/s	|   V	|   V	|
|Nginx |  V 	|   20232 req/s	|   108 req/s	|   V	|   X	|



## Choix et justification d'une solution

Nous allons utiliser Apache. C'est un serveur web polyvalent qui permet très bien le déploiement de site static et dynamique. Contrairement a Nginx qui gère le static mais au niveau du dynamique il a besoin d'un processus externe(php-fpm).


## Liste des tâches

- [x] Installation Apache
- [x] configuration du server pour le site virine www.woodytoys.be
- [ ] tester le site en allant a l'url www.MES-A1.ephec-ti.be
- [ ] configuration du server pour le site b2b  b2b.woodytoys.be
- [ ] installation MySQL
- [ ] configuration MySQL
- [ ] configuration de l'utilisation du php pour le backend du site b2b
- [ ] tester le site en allant a l'url b2b.MES-A1.ephec-ti.be
- [ ] Ajout d'un certificat ssl sur les deux sites

Sources:

* Tremblay, J. (2020, 5 mai). Comparatif Apache vs Nginx 2020 Points Forts et Faibles. Lequel choisir. Tophebergeur Blog. https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:%7E:text=La%20principale%20diff%C3%A9rence%20entre%20Apache,requ%C3%AAtes%20pour%20un%20seul%20thread.
