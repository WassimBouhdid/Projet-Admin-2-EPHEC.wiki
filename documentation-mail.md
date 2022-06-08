# Organisation des configurations 

On peut retrouver les fichiers de configuration : [[https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/tree/main/Mail ]]

Dans le dossier configFiles Dns on peut retrouver.

* le fichier main.cf : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/dns/configFilesDns/MES-A1.ephec-ti.be

Il s'agit du fichier principale de configuration de postfix

* Le fichier de configuration de Dovecot : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/Mail/configFilesMail/dovecot.conf

Fichier principale de configuration de Dovecot

Un dockerfile: https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/Mail/Dockerfile.dockerfile

Dans le container tout les fichiers de configuration seront ajoutés dans le dossier etc/bind.
 
# Maintenance

## commandes utiles

installer Postfix.
`apt-get install Postfix`

lancer le service Postfix.
`postfix start`

arrêter le service Postfix.
`postfix stop`

affichage du status du service Postfix.
`postfix status`

lancer le service dovecot .
`service dovecot start`

Arrêtez le service dovecot .

`service dovecot stop`

mettez à jour Dovecot.

` apt-get update`
` apt-get upgrade Dovecot`

## Procédure pour mettre à jour le(s) logiciel(s) serveur

Arrêtez le service Postfix.

`postfix stop`

mettez à jour Postfix.

` apt-get update`
` apt-get upgrade Postfix`

Arrêtez le service dovecot .

`service dovecot stop`

mettez à jour Dovecot.

` apt-get update`
` apt-get upgrade Dovecot`



# ajouter/supprimer/modifier

## Ajouter un utilisateur

` adduser [nom de l'utilisateur] `

ajouter dans le dossier /home/[nom de l'utilisateur] un fichier .muttrc dans lequel il faut mettre les consignes de configuration de mutt.

exemple : 

``` 
set from="toto@MES-A1.ephec-ti.be"
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://mail.MES-A1.ephec-ti.be:25"

# Imap settings
set spoolfile="imap://toto@MES-A1.ephec-ti.be/"
set imap_user = "toto@MES-A1.ephec-ti.be"
set imap_pass = "toto"
set folder = "imap://toto@mail.MES-A1.ephec-ti.be/"

set editor = "nano"
```

L'utilisateur pourra rentre utiliser l'interface mutt en lançant la commande suivante:
`mutt`

## supprimer un utilisateur

`userdel -f [nom d'utilisateur]`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

* Les logs de Postfix qui se trouvent dans le dossier /var/log/postfix.log
* Les logs de dovecotqui se trouvent dans le dossier /var/log/dovecot.log
* Netstat : Affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute. (apt install net-tools)
* ps -A: Affichage des processus qui tournent sur la machine.
* postfix check : Permet de vérifier la configuration des fichiers de postfix.
* nmap : Permet d'identifier et lister les ports ouverts.
* mailutils (apt install mailutils )
* la commande mail qui permet l'envoie de mail simple afin de tester les envoies
* telnet (apt install telnet)

apt-get install -y mailutils

* tcpdump : Alternative à Wireshark en ligne de commande.

comment installer tcpdump ?

`apt-get install tcpdump`

pour lancer tcpdump.

`tcpdump -i [nom de l'interface sur laquelle on veut une capture]`


## Erreurs fréquentes

- Oubli de mettre un point à la fin de chaque FQDN -> cause une répétition du nom de domaine à la fin du FQDN erroné
- Erreur délégation ( glue records ) -> bien s'assurer d'avoir ajouté la délégation dns au niveau du DNS parent via une glue records
