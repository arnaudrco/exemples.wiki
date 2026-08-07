8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique. 

Réticulum est le premier estomac des ruminants et un réseau très fin de fibres et de vaisseaux 

<img width="331" height="359" alt="image" src="https://github.com/user-attachments/assets/40096243-70fd-467b-ae98-8dacd7fa3cfb" />

Source https://commons.wikimedia.org/wiki/File:Rough_endoplasmic_reticulum.JPG

Réticulum est aussi un réseau qui fonctionne sur n'importe quel support (LoRa, WiFi, Ethernet, radio amateur) 

<img width="688" height="490" alt="image" src="https://github.com/user-attachments/assets/4aac4af4-6d67-4091-be61-b85553e6b9f7" />

prototype dans une boite de chocolat

<img width="175" height="244" alt="image" src="https://github.com/user-attachments/assets/69409275-4c89-4772-938c-85440664bb46" />


# Recycler un téléphone

Mon téléphone fonctionne parfaitement, mais toutes les applications se désistallent les unes après les autres. Veuillez mettre à jour ! Mise à jour impossible. Reticulum? Messagerie d'un téléphone sans carte sim sans wifi sans application bancaire ..  Même le bluetooth fonctionne avec ! A gauche le bidon avec une power banque

<img width="383" height="422" alt="image" src="https://github.com/user-attachments/assets/69ed6847-2dac-4f33-b75a-3af5ccfa7b98" />

Jean Pierre a fait une démonstration éblouissante de reticulum ; avec 2 téléphones sans cartes SIM, nous pouvons communiquer en utilisant un module à une dizaine d'euros relié sans fil au téléphone ; il a monté un répondeur avec une version allégée de reticulum NOMADNET et une messagerie LXMD capable d'enregistrer les messages non lus pour les renvoyer à intervalle régulier : impressionnant !


# Essai avec montage XIAO

echange entre 2 montages XIAO et HELTEC

<img width="426" height="544" alt="image" src="https://github.com/user-attachments/assets/b2416833-9a3f-4169-bb74-72754d29610a" />

installation avec rnodeconf

    rnodeconf --autoinstall --baud-flash 115200


<img width="629" height="211" alt="image" src="https://github.com/user-attachments/assets/aa534647-e09b-4f14-9d00-813e6471c313" />

XIAO est present sur /dev/ttyACM0

    rnodeconf -i /dev/ttyA*

<img width="646" height="339" alt="image" src="https://github.com/user-attachments/assets/ee26be8c-6565-4a81-8b2a-f8c71720759f" />


# Essai avec montage Heltec

<img width="658" height="671" alt="image" src="https://github.com/user-attachments/assets/9865fa9c-4ccc-4dc0-b274-9f6c30fcd374" />


Pas facile ; je lance une tache de fond qui supervise de module

    rnsd -vv

Avec la commande terminal T

    rnodeconf /dev/ttyUSB0 -T

je rentre les données 

<img width="421" height="243" alt="image" src="https://github.com/user-attachments/assets/099bf05e-8343-4023-8c4e-1f14487833a7" />

fichier de [CONFIGURATION](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/config)

<img width="404" height="374" alt="image" src="https://github.com/user-attachments/assets/28e2a89e-9d63-4b13-b740-7b9c3f48115a" />

Essais réalisés par Jean Pierre à Orsay

<img width="894" height="643" alt="image" src="https://github.com/user-attachments/assets/bfe3a0d5-0c00-42fb-a8e3-fc11c5e6e004" />

Les 2 modules sont placés à coté puis à distance

<img width="881" height="575" alt="image" src="https://github.com/user-attachments/assets/ca40609f-76e3-47c0-aac5-50b8dbc6202a" />

| test | RSSI | SNR |
| --- | --- | --- |
| piece à cote | RSSI : -60 dBm  |  SNR : 9.75 dB |
| voiture en bas de l'entrée | RSSI : -72 dBm  |  SNR : 10.25 dB |

# Montage entre 3 modules

Nous avons 2 modules RNODE et un [serveur monté avec un rasperry PI ](https://github.com/arnaudrco/exemples/wiki/LORA-frugal#n%C5%93uds-fixes-autonomes)

<img width="434" height="605" alt="image" src="https://github.com/user-attachments/assets/2f1a7fe3-d36b-4ef2-9164-09a9e4fa9e83" />


# reticulum

<img width="1084" height="801" alt="image" src="https://github.com/user-attachments/assets/af6be0eb-c346-49b5-b516-847c9e23c9d3" />

"Le réseau mesh chiffré qui n'a besoin de rien"


    fonctionne sur n'importe quel support (LoRa, WiFi, Ethernet, radio amateur) et permet de mixer plusieurs médiums dans le même mesh pour transiter fichiers, appels vocaux et shell distants
    Chiffrement puissant contrairement aux réseaux mesh classiques
    Installation triviale, consomme 150 bps en LoRa longue portée, entièrement hors-ligne et sans dépendance aux géants du web

https://korben.info/reticulum-reseau-mesh-off-grid.html


# monter son propre RNODE

je galère pour installer un réseau réticulum sur l'ensemble de la vallée de l’Yvette ; Reticulum propose de monter son propre RNODE; j'ai choisi un esp32 avec une carte 1278 ; l'ensemble a un cout de l'ordre de 5€ !  

<img width="375" height="483" alt="image" src="https://github.com/user-attachments/assets/92da8a97-5c17-4d6e-9b50-02457e8e5448" />

    rnodeconf --autoinstall --baud-flash 115200

<img width="616" height="200" alt="image" src="https://github.com/user-attachments/assets/f52e89c6-d460-49c2-a095-28d02a780aba" />

2. Connexion SX1278 → ESP32 HUZZAH32

| SX1278 | ESP32 HUZZAH32 |
| --- | --- |
| MOSI | GPIO23 (MOSI) |
| MISO | GPIO19 (MISO) |
| SCK | GPIO18 (SCK) |
| NSS/CS | GPIO5 |
| RESET | GPIO14 |
| DIO0 | GPIO26 |
| VCC | 3V3 |
| GND | GND |

pour afficher la configuration

    rnodeconf -i /dev/ttyUSB0

Pour configurer l'application "sideband" de Reticulum : ouvrir le fichier "config" dans le dossier .reticulum

aucune programmation ici : la configuration est tranmise à  reticulum directement

    [reticulum]
        # Interface LoRa
        [[RNode]]
        type = RNodeInterface
        interface_enabled = True
        port = /dev/ttyUSB0
        name = MonRNode
        frequency = 433775000
        bandwidth = 125000
        txpower = 14
        sf = 7
        cr = 5
        implicit = False

Pour ceux qui veulent programmer les sx12xx https://github.com/StuartsProjects/SX12XX-LoRa 



# réglage d'un module du commerce

Reticulum propose un firmware pour HELTEC ; dans l'interface sideband, supprimer l'accès à bluetooth pour pouvoir lire sur USB (icone BLE)

<img width="632" height="445" alt="image" src="https://github.com/user-attachments/assets/5cf779a6-96df-4b71-9ab1-2eb5ce21a76e" />

les paramètres F (868) ,BW (125 KHz),  SF (9) doivent être identiques

<img width="337" height="498" alt="image" src="https://github.com/user-attachments/assets/09f1b796-095d-420d-8a5b-c5051caff88f" />

le mode "Announce" envoie un code d'identification  

<img width="367" height="228" alt="image" src="https://github.com/user-attachments/assets/97a65849-2e44-4cd3-a032-f707c0fa2096" />

video pour UK https://www.youtube.com/watch?v=aBt56UpaQ0E&t=6

<img width="638" height="355" alt="image" src="https://github.com/user-attachments/assets/cc164b92-bc87-4846-aa28-07a6f7038340" />


## Réseau RNS

Reticulum Network Stack, système de communication open source longue portée, un peu comme Meshastic avec de la communication longue portée, mais marche sur différents réseaux, genre wifi, ethernet, radio LoRa, etc.

<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/bc6ddfc7-7f10-4cee-93d7-ae2d43fa1aca" />

https://github.com/markqvist/Reticulum

## Noeud (Rnode)

<img width="764" height="538" alt="image" src="https://github.com/user-attachments/assets/edacffa4-24cf-43f4-81bb-880f0e4a968e" />

https://unsigned.io/rnode-with-anything/

# Identité 

Dans Reticulum, les clés publiques sont générées automatiquement et servent à l’authentification des nœuds et des destinations LXMF (comme dans Sideband). Elles sont basées sur Curve25519 (X25519 pour le chiffrement ECDH).

Comment obtenir ta clé publique
1. Depuis Sideband
Ouvre Sideband → Settings → Identity.

Ta Public Key ou Destination Hash s’affiche directement. C’est ce que tu partages avec tes contacts.

2. Depuis Reticulum CLI

Affiche ton hash de destination (52 caractères hexadécimaux) qui contient ta clé publique intégrée.

     rnstatus

3. Générer une nouvelle identité

Crée une nouvelle paire de clés et met à jour ~/.reticulum/config.

      rnsd --newidentity

Partager sa clé publique
Pour chatter : utilise l’announce automatique de Sideband. Quand tu lances Sideband avec RNode connecté, il diffuse automatiquement ton hash/clé publique sur le réseau LoRa.

Manuellement : copie ton hash de 52 caractères depuis rnstatus et partage-le hors réseau (papier, QR code, etc.).

Exemple pratique
text
Ton hash : 3f2a9c8b4e1d7f6a2b5c8d9e0f1a3b4c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f
C’est cette chaîne que tes contacts ajoutent dans Sideband pour t’envoyer un message direct.

Dans Sideband
Menu → Announces : tu vois les clés publiques des pairs proches.

Sélectionne une annonce → Converse : Sideband utilise automatiquement la clé publique pour chiffrer E2E.

Pas besoin de clé manuelle si vous êtes sur le même réseau LoRa : les announces automatiques font tout le travail !

# Comprendre [LORA](https://github.com/arnaudrco/exemples/wiki/LORA) avec reticulum 

pour transmettre un message sur LORA voir https://codeberg.org/randogoth/lora-transmit.git

    loratransmit --freq 917500000 /dev/ttyACM0 "Hello World"

Il faut régler les paramètres de transmission

<img width="651" height="240" alt="image" src="https://github.com/user-attachments/assets/6d4a30a4-5caf-4162-a445-29e5f3b7c27f" />

loramon pour écouter la bande LORA

    pipx install loramon

<img width="522" height="87" alt="image" src="https://github.com/user-attachments/assets/883833ab-7cb3-48bd-a89c-c75153bea47c" />

une fois installé

<img width="758" height="172" alt="image" src="https://github.com/user-attachments/assets/2aa724c8-9742-405a-bb89-8a35e211efc4" />

liens sur https://github.com/lorien/awesome-reticulum

https://github.com/user-attachments/assets/dcea71f7-7a1a-4265-a444-a3d5600fc14b



# Reticulum sur PC

Reticulum installé sur un HELTEC V2 tout prêt

<img width="376" height="422" alt="image" src="https://github.com/user-attachments/assets/c47453cf-6973-44e5-9760-9550443f5b9e" />

Reticulum s'installe aussi sur PC

    sudo apt install pipx

    pipx install rns

Il créé les commandes 

<img width="484" height="239" alt="image" src="https://github.com/user-attachments/assets/45c4a40e-01e9-4685-8850-4bf0a5080ff5" />

commande rnodeconf /dev/ttyUSB0 

<img width="629" height="409" alt="image" src="https://github.com/user-attachments/assets/eef8b174-6156-4aba-b3ac-ef6ea4042283" />

l'adresse est dans le menu préférence

<img width="319" height="550" alt="image" src="https://github.com/user-attachments/assets/42a5ebd5-ffbc-4137-8011-56b4cf20ca8b" />

## comprendre le format de message 

Reticulum utilise LXMF, un format de message léger, chiffré et routé automatiquement par Reticulum. 

Sideband est un client LXMF prêt à l’emploi.

Les messages LXMF transitent via RNode

léger et extensible (LXFM) https://github.com/markqvist/LXMF/blob/master/README.md



* [références robots](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences#robots)
* [Code robot SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)
* [Code robot SJ2022 avec télécommande IR](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)

1. [socle en bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA)

* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Aller plus loin sur le site CROUS

* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)