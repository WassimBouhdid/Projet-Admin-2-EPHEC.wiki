# Organisation des configurations 

On peut retrouver les fichiers de configuration : [[https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/tree/main/dns ]]

Dans le dossier configFiles Dns on peut retrouver.
* le fichier de zone MES-A1.ephec-ti.be : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/dns/configFilesDns/MES-A1.ephec-ti.be

Fichier contenant les ressources records de la zone MES-A1.ephec-ti.be.
* Le fichier de configuration Bind9 : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/dns/configFilesDns/named.conf

fichier de configuration générales de bind. C'est dans ce fichier que les zones sont nommées et listées.

Un dockerfile: https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/dns/Dockerfile.dockerfile

Dans le container tout les fichiers de configuration seront ajoutés dans le dossier etc/bind.
 
# Maintenance

## commandes utiles

lancer le service bind9.
`service named start` ou named -g -& (-& permet de lancer le service en arrière plan)

arrêter le service bind9.
`service namedstop`

affichage du status du service bind9.
`service namedstatus`

## Procédure pour mettre à jour le(s) logiciel(s) serveur

Arrêtez le service bind.

`service bind9 stop`

mettez à jour Bind9.

` apt-get update`
` apt-get upgrade Bind`

mettez à jour Bind9.

`apt-get install bind9`

# ajouter/supprimer/modifier

## named.conf


## fichiers de zone

Lors de l'ajout d'une nouvelle zone il faut bien configurer le $ORIGIN qui sera le nom de la zone.

ATTENTION : ne pas oublier le "." à la fin !!

Ajout de service dans votre fichier de zone:

`[nom du service] IN [ressource records][ adresse IP du vps sur lequelle le service est hébergé]`

### Les différentes RR

* A : contient une adresse IPv4
* AAAA : contient une adresse IPv6
* SOA : contient des informations concernant au serveur autoritaire du domaine
* CNAME : Définition d'un alias
* MX : renvoie vers un un serveur mail
* NS : Indique quel serveur DNS fait autorité
* SRV : contient des informations sur un serveur d'autres services

Lorsque vous ajoutez de nouveaux éléments dans la configuration de Bind il vous faut relancer le serveur DNS afin que les changements soient pris en compte. Pour cela vous pouvez utiliser cette commande:

`service bind9 restart`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

* Les logs de Bind9 qui se trouvent dans le dossier /var/log/named/named.log
* Netstat : Affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute.
* ps -A: Affichage des processus qui tournent sur la machine.
* named-checkconf -z : Permet de vérifier la configuration du fichier etc/bind/named.conf mais aussi la configuration des qui sont listé dans celui-ci.
* named-checkzone [fichier de zone] : Permet de vérifier la configuration d'un fichier de zone.
* dig : dig @[adresse DNS] [nom qui doit être testeé]
* ping 
* nmap : Permet d'identifier et lister les ports ouverts.
* dnsutils : package contenant divers outils aidant à debug des services dns.
comment installer install ?

apt-get install -y dnsutils

* tcpdump : Alternative à Wireshark en ligne de commande.

comment installer tcpdump ?

`apt-get install tcpdump`

pour lancer tcpdump.

`tcpdump -i [nom de l'interface sur laquelle on veut une capture]`

## Erreurs fréquentes

- Oubli de mettre un point à la fin de chaque FQDN -> cause une répétition du nom de domaine à la fin du FQDN erroné
- Erreur délégation ( glue records ) -> bien s'assurer d'avoir ajouté la délégation dns au niveau du DNS parent via une glue records







# Maintenance du VPS

Explique comment mettre à jour et configurer adéquatement un VPS vierge (ex : mises à jour des packages, installation de Docker, organisation des fichiers, gestion des utilisateurs, …).  






# Guide de déploiement 

Explique comment déployer chaque service sur un VPS vierge (idéalement : une commande docker run ou docker-compose up)