# Analyse de sécurité

##  Identification des risques

###  DOS / déni de service

Les attaques de déni de service vise a saturé le réseaux ou une machine ce qui occasionne une forte diminution de la performance(vitesse, qualité du son).
Dans le cas de la VoIP, cette attaque ce fait par le billet de bot qui réalise beaucoup d'appel.

###  Spam

Provients d'une grande quantité de bots qui utilise simultanémant le service. Cela cause des ralentissements et diminution de la qualité audio

###  Les connexion non autorisées

Un utilisateur non autorisé s'est procuré l'accès à un compte utilisateur et l'utilise a des fins frauduleuse ;(appel couteux)

###  Les détournements d’appel (man in the middle)

Un utilisateur frauduleux redirige le traffic VoIp vers son réseaux. En faisant ça il a accès au transmission vocaux qui passe et il peut les écouter.

###  Phishing

Le phishing es une technique qui est utilisé pour à tromper les utilisateurs et les inciter à fournir leurs informations personneles.

### Virus & Malwares

Les virus et malwares sont des logiciels malveillants qui sont créé pour endommager des système informatique. Les virus et malwares peuvent donc attaqués notre service VoIP et récupéré des données et diminuer les performances du système.

##  Contre-mesures contrant les risques identifiés

### Firewall

Un firewall s'occupe de bloquer et/ou d'accepter le trafic entrant et sortant d'un port, d'une interface.

### Formation afin d'appendre les équipes pour éviter le phishing, les virus et les malwares



### sécurisation des compte SIP

# Contre-mesures mises en place

Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.  

# source

* [1] Robine, C. (2022, 24 février). VoIP et sécurité : les 5 bonnes pratiques à connaître | Aircall. Aircall Blog. Consulté le 20 mai 2022, à l’adresse https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/

* [2] Alsteg, A. (2019, 19 décembre). Nos conseils pour sécuriser un réseau VoIP - Le Blog d'Axialys. Le Blog d’Axialys. Consulté le 20 mai 2022, à l’adresse https://blog.axialys.com/nos-conseils-pour-securiser-un-reseau-voip/

* [3] Malvé, C. (2022, 9 mars). Sécurité de votre téléphonie IP : tout ce qu’il faut savoir - Le Blog d'Axialys. Le Blog d’Axialys. Consulté le 20 mai 2022, à l’adresse https://blog.axialys.com/securite-de-votre-telephonie-ip-tout-ce-quil-faut-savoir/