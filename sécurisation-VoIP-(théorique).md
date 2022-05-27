# Analyse de sécurité

##  Identification des risques

###  DOS/déni de service [1] [2] [3]

Les attaques de déni de service visent à saturer le réseau ou une machine ce qui occasionne une forte diminution de la performance (vitesse, qualité du son).
Dans le cas de la VoIP, cette attaque se fait par le billet de bot qui réalise beaucoup d'appels.

###  Spam [1] [2] [3]

Proviens d'une grande quantité de bots qui utilise simultanément le service. Cela cause des ralentissements et diminution de la qualité audio.

###  Les connexions non autorisées [1] [2] [3]

Un utilisateur non autorisé s'est procuré l'accès à un compte utilisateur et l'utilise à des fins frauduleuses ;(appel couteux)

###  Les détournements d’appel (man in the middle) [1] [2] [3]

Un utilisateur frauduleux redirige le trafic VoIp vers son réseau. En faisant ça, il a accès aux transmissions vocales qui passent et il peut les écouter.

###  Phishing [1] [2] [3]

Le phishing es une technique qui est utilisée pour à tromper les utilisateurs et les inciter à fournir leurs informations personnelles.

### Virus & Malwares [1] [2] [3]

Les virus et malwares sont des logiciels malveillants qui sont créé pour endommager des systèmes informatiques. Les virus et malwares peuvent donc attaquer notre service VoIP et récupéré des données et diminuer les performances du système.

##  Contre-mesures contrant les risques identifiés

### Firewall

Un firewall s'occupe de bloquer et/ou d'accepter le trafic entrant et sortant d'un port, d'une interface.

### Formation afin d'appendre les équipes pour éviter le phishing, les virus et les malwares

La source la plus grande phishing et d'infections par des virus et des malwares est l'erreur humaine. Si des formations sont réalisé afin de prévenir des danger du phishing, des virus et des malwares alors on observera une grande diminution des attaques.

### Sécurisation des comptes SIP  

Les utilisateurs SIP devront posséder un mot de passe d'une longueur suffisante (Minimum : 12 caractères) et contenir au moins une lettre majuscule, un chiffre et un caractère spécial.
De plus, ces Mots de passe devront être chiffrées. Pour empêcher le brute force sur les connexions au compte utilisateur SIP, on peut configurer Fail2Ban afin de bannir les demandes de connexions suspectes.

##  Configuration de sécurité

# source

* [1] Robine, C. (2022, 24 février). VoIP et sécurité : les 5 bonnes pratiques à connaître | Aircall. Aircall Blog. Consulté le 20 mai 2022, à l’adresse https://aircall.io/fr/blog/voip-fr/voip-et-securite-les-5-bonnes-pratiques-a-connaitre/

* [2] Alsteg, A. (2019, 19 décembre). Nos conseils pour sécuriser un réseau VoIP - Le Blog d'Axialys. Le Blog d’Axialys. Consulté le 20 mai 2022, à l’adresse https://blog.axialys.com/nos-conseils-pour-securiser-un-reseau-voip/

* [3] Malvé, C. (2022, 9 mars). Sécurité de votre téléphonie IP : tout ce qu’il faut savoir - Le Blog d'Axialys. Le Blog d’Axialys. Consulté le 20 mai 2022, à l’adresse https://blog.axialys.com/securite-de-votre-telephonie-ip-tout-ce-quil-faut-savoir/