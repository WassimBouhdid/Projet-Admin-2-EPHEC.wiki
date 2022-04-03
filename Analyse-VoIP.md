# Besoins techniques 
L'entreprise doit pouvoir être joignable en VoIP depuis l'extérieur et être redirigé vers le secrétariat. 
En interne l'entreprise doit également avoir un service VoIP comprenant, un poste pour les ouvrier dans l'atelier et le hangar service interne uniquement. Le secrétariat dispose d'un softphone pour contacter aussi bien en interne qu'externe. Les comptables ont tout les deux un poste avec le même numéro, ils peuvent joindre n'importe qui en interne sauf le directeur. Les commerciaux doivent pouvoir joindre tout le monde sauf le directeur et pouvoir téléphoner depuis leur smartphone en déplacement. La Direction qui doit pouvoir joindre tout le monde ainsi que l'extérieur, il ne peut pas être joignable directement sans passer par le secrétariat.
Une boîte vocale doit être mise à disposition des employé.

# Identification et comparaison des solutions possibles
* A. Asterisk spécialement pour système Unix
* B. Elastix 

# Comparatif (non finalisé)
| Solution |Prix par an  	|OS|  Avantages|   Inconvénients|
|---   |---	|---	|---	|---	|
| Asterisk |   Gratuit |   	Linux|   Très bonne sécurité, Documentation disponible pour la configuration	|   Ne prends que le protocole SMTP en charge	|
|Elastix |  Gratuit  	|   	Linux|   Réduit les coups car exploite entièrement le réseau internet de l'entreprise Flexible évoluie rapidement	|   Niveau de sécurité faible	|
| Dovecot|   Gratuit 	|   	IMAP POP3|   Axé sur la sécurité	|   Nécéssite l'installation de Postfix au préalable	|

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
