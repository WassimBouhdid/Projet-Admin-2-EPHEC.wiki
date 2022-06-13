# Organisation des configurations 

On peut retrouver les fichiers de configuration : [[https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/tree/main/Mail ]]

Dans le dossier configFilesMail Dns on peut retrouver.

* le fichier main.cf : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/Mail/configFilesMail/main.conf

Il s'agit du fichier principal de configuration de postfix

* Le fichier de configuration de Dovecot : https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/Mail/configFilesMail/dovecot.conf

Fichier principale de configuration de Dovecot

Un dockerfile: https://github.com/WassimBouhdid/Projet-Admin-2-EPHEC/blob/main/Mail/Dockerfile.dockerfile

Dans le container, tout les fichiers de configuration seront ajoutés dans le dossier etc/bind.
 
# Maintenance

## commandes utiles

Installer Postfix.
`apt-get install Postfix`

Lancer le service Postfix.
`postfix start`

Arrêter le service Postfix.
`postfix stop`

Affichage du status du service Postfix.
`postfix status`

Lancer le service dovecot .
`service dovecot start`

Arrêtez le service dovecot .

`service dovecot stop`

Mettez à jour Dovecot.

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

## Ajouter un utilisateur sur un post client

` adduser [nom de l'utilisateur] `

ajouter dans le dossier /home/[nom de l'utilisateur] un fichier .muttrc dans lequel il faut mettre les consignes de configuration de mutt.

exemple : 

``` 
set from="[username]@MES-A1.ephec-ti.be"
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://mail.MES-A1.ephec-ti.be:25"

# Imap settings
set spoolfile="imap://[username]@MES-A1.ephec-ti.be/"
set imap_user = "[username]@MES-A1.ephec-ti.be"
set imap_pass = "[password]"
set folder = "imap://[username]@mail.MES-A1.ephec-ti.be/"

set editor = "nano"
```

L'utilisateur pourra rentre utiliser l'interface mutt en lançant la commande suivante :
`mutt`

## supprimer un utilisateur

`userdel -f [nom d'utilisateur]`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

* Les logs de Postfix qui se trouvent dans le dossier /var/log/postfix.log
* Les logs de dovecotqui se trouvent dans le dossier /var/log/dovecot.log
* Netstat : affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute. (apt install net-tools)
* ps -A: Affichage des processus qui tournent sur la machine.
* postfix check : Permet de vérifier la configuration des fichiers de postfix.
* nmap : Permet d'identifier et de lister les ports ouverts.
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

* Erreur 1:

symptômes :  

Lorsque vous envoyé un mail vers une adresse mail microsoft ( @outlook, @hotmail,ect ) ou vers une adresse google mail ( @gmail ) vous recevez dans vos logs postfix un message disant que les mx de google et microsoft refuse la réception du mail car l'adresse ip de votre vps se trouve dans la blacklist de spamaus.

explication :

Il est bien sur normal que des entreprises aussi grandes que Google et Microsoft protège leur serveur mail avec des blacklists. Ils ne laissent pas n'importe qui utiliser leurs serveurs. Lorsque vous envoyez des emails vers des adresses mails Google ou Microsoft il se peut qu'ils ajoutent votre adresse ip à leur blacklist.

solution :  

Pour réglé le problème, il faut se diriger sur le site de spamaus. A l'url : https://check.spamhaus.org/
Ensuite, Il faut entrer dans le formulaire l'adresse ip de votre vps blacklisté et suivez les consignes afin de l'enlever de la blacklist. 
Après avoir suivis toutes les étapes, vous recevrez peu de temps après une réponse à votre ticket. Si elle est positive, attendez quelque dizaines minutes et vous pourrez envoyez des mails depuis votre domaine vers une adresse mail google et Microsoft.

* Erreur 2:

symptômes :  

Lorsque vous envoyer un email depuis une adresse mail personnel vers un utilisateur du domaine, vous recevez en retour un mail de Microsoft ou de Google vous disant que le serveur SMTP refuse votre mail.

explication :

Il s'agit d'une erreur de configuration postfix. 

solution :  

Pour réglé le problème il faut bien ajouter la liste des adresse IP que Postfix va accepter
