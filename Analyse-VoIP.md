# Besoins techniques 
L'entreprise doit pouvoir être joignable en VoIP depuis l'extérieur et être redirigé vers le secrétariat. 
En interne l'entreprise doit également avoir un service VoIP comprenant, un poste pour les ouvrier dans l'atelier et le hangar service interne uniquement. Le secrétariat dispose d'un softphone pour contacter aussi bien en interne qu'externe. Les comptables ont tout les deux un poste avec le même numéro, ils peuvent joindre n'importe qui en interne sauf le directeur. Les commerciaux doivent pouvoir joindre tout le monde sauf le directeur et pouvoir téléphoner depuis leur smartphone en déplacement. La Direction qui doit pouvoir joindre tout le monde ainsi que l'extérieur, il ne peut pas être joignable directement sans passer par le secrétariat.
Une boîte vocale doit être mise à disposition des employé.

# Identification et comparaison des solutions possibles
* A. Asterisk spécialement pour système Unix
* B. Elastix nombreuse fonctionnalité disponible

# Comparatif (non finalisé)
| Solution |Prix par an  	|OS|  Avantages|   Inconvénients|
|---   |---	|---	|---	|---	|
| Asterisk |   Gratuit |   	Linux|  	|   	|
|Elastix |  Essai Gratuit Puis Payant |   	Linux|   Réduit les coups car exploite entièrement le réseau internet de l'entreprise Flexible évoluie rapidement	|   


# Choix et justification d'une solution

* Asterisk pour sa gratuité, fiabilité et robustesse cela fait de lui un des plus utilisé pour la VoIP. Il dispose d'une messagerie vocale, de la redirection d'appels?

# Element de configuration

- [] Installer et configurer le service VoIP
- [] faire une table d'adressage
- [] Passer un appel en interne
- [] Mettre en place la redirection
- [] Bloquer l'appel vers certains numéro
- [] Emettre et recevoir des appels de l'extérieur

Sources:

* https://wikimemoires.net/2011/03/etude-comparative-des-plateformes-voip-et-asterisk/ 
* https://fr.wikipedia.org/wiki/Asterisk_(logiciel)
* https://en.wikipedia.org/wiki/Elastix