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

Parmi les candidats identifiés plus haut, présenter celui qui a été choisi.  Indiquez quels éléments ont permis de sélectionner cette solution particulière, et mettez en avant en quoi elle convient spécifiquement au besoin client.  

## Schéma du réseau WoodyToys

<Lien permettant l'affichage du schéma global>

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 

Sources:

* Tremblay, J. (2020, 5 mai). Comparatif Apache vs Nginx 2020 Points Forts et Faibles. Lequel choisir. Tophebergeur Blog. https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/#:%7E:text=La%20principale%20diff%C3%A9rence%20entre%20Apache,requ%C3%AAtes%20pour%20un%20seul%20thread.
