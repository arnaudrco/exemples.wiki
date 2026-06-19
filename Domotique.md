8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication  [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki)micro-python [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog ateliers numériques 

Amusez vous à automatiser votre maison ! Il est possible d'acheter une installation de domotique toute faite ; le plus amusant est de la construire pas à pas et à très peu de frais avec des logiciels libres et un peu de matériel ; il est même possible de récupérer du matériel d'occasion pour faire un serveur ; en procédant de façon progressive nous allons voir notre installation s'agrandir rapidement, nous comprendrons les mécanismes en jeu : nous allons créer des **objets connectés** qui seront intégrés dans un **réseau de communication** et jouer avec les **automatismes** des échanges de messages, de visualisation ou de commandes des appareils !

# Lapin connecté

Ne jeter pas vos vieux Nabaztag. Depuis que le projet a été arreté, ils ne fonctionnent plus.  "Lancé sur le marché en juin 2005 et sorti dans une version plus moderne (Nabaztag : tag) en 2006, le Nabaztag est l’aïeul des objets connectés et des haut-parleurs intelligents. Il clignote, remue des oreilles et diffuse les informations sélectionnées par les utilisateurs lorsqu’il est connecté au Wi-fi." Comprendre les objets connectés permet d'être pied et poing lié à un industriel et de réparer 

<img width="818" height="760" alt="image" src="https://github.com/user-attachments/assets/5b5ced77-220a-404d-bd80-68960329c79d" />

https://papacitoyen.reves-connectes.com/blog/2023/01/20/nabaztag-reborn-redemarrez-votre-objet-communiquant/

# [Objets-connectés météo](https://github.com/anumby-source/jouets/wiki/Objets-connect%C3%A9s-m%C3%A9t%C3%A9o)
# [lampe-connectée-LED-multicolore](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)

# objets

Amusez vous à construire vos propres objets connectés ! Il existe plusieurs outils : le plus simple est peut-être WLED

![esp](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-esp.png)

## WLED

Amusez vous à construire [Une-lampe-connectée-LED-multicolore](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore) avec un module très économique ( quelques euros ). Sans programmation, sans installation de logiciel en branchant un module esp sur une prise USB de votre PC ! Avec une led neopixel et un esp, voici notre premier objet connecté

![neo](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-neo.png)

## ESP Easy

mon outil préféré est esp-easy qui est un mécano pour ajouter des  [afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs) ou des [capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) sur le module esp connecté en wifi : ici un afficheur à segment sur l'avant et un capteur de pression branché à l'arrière. Dès que le module est connecté sur le réseau wifi, l'horloge se met à l'heure d'internet et je peux même piloter la luminosité de l'afficheur et lire la température et la pression à distance 

![horloge](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-horloge.png)

les entrées sont paramétrables avec le menu "hardware" en reliant les 2 fils SDA et SCL du capteur sur les entrées GPIO 12 et 13 de l'esp

![esp](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-hardware.png)

L'onglet "Controller" de esp-easy est pour paramétrer les envois de messages automatiques pour ThingSpeak,Domoticz ou OpenHab du chapitre suivant [les automatismes](#automatismes) 

![esp](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-control.png)

esp-easy sur un matériel SonOff. Amusez vous à rentrer des [règles](https://espeasy.readthedocs.io/en/latest/Rules/Rules.html) pour ajouter un bouton interrupteur

![sonoff](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-sonoff.png)

esp-easy avec un GPS 

![gps](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-gps.png)


## Tasmota

![image](https://github.com/arnaudrco/exemples/assets/90700891/ae2406c7-50b6-4eb7-96bb-b15223bb205c)

Tasmota est très pratique pour relier des capteurs et les visualiser. Amusez-vous à connecter la sonde ampèremétrique [pzem](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM) avec ses broches RX et TX sur une prise USB ou un module connecté

### références

sonde ampèremétrique [pzem](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)

Tuto [compile-own-tasmota-firmware-on](https://blog.denninger.at/2020/compile-own-tasmota-firmware-on/)



# reseau

Amusez vous à construire votre réseau de communication ! Le réseau domestique avec une box wifi se visualise en entrant l'adresse de sa box. Pour une bbox https://mabbox.bytel.fr/peripherique.html

![box](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-box.png)

La couche réseau contient des adresses xx.xx.xx.xx comme tasmota 192.168.1.65 : amusez vous à taper l'adresse dans un navigateur, vous allez rentrer dans votre objet connecté !

![tasmota](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-tasmota.png)

notre esp tasmota est bavard en fait : si nous ouvrons l'onglet console, les messages envoyés sont lisibles. Nous allons lire ces messages dans la partie suivante : échanges d'information par MQTT

![console](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-console.png)


# automatismes

## un réseau sans logiciel de domotique avec MQTT

[un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)


## visualisation d'information par node-red

amusez vous à construire des automatismes ! 

Avec [node-red](https://deltalabprototype.fr/wp-content/uploads/2019/10/Serveur-NodeRED.pdf) vous créer des tableaux de bords pour visualiser les informations : un interrupteur pour commander une lampe, une jauge de température et une jauge d'humidité 

![mqtt](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-temperature.png)

vous pouvez créer autant de jauges que vous voulez en multipliant les noeuds

![jauge](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-jauge.png)

c'est très pratique : amusez vous à choisir des tableaux de bords (dashboard) en les installant 

![dashboard](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-dashboard.png)

L'outil [node-red](http://hallard.me/pitinfo/) associe des nœuds comme des briques et vous reliez les nœuds ensemble

![mqtt](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-red.png)

Amusez vous à ajouter des pièces ! Un capteur Wemos de température et de pression est installé à la cave et donne une bonne idée pour suivre le vieillissement des bouteilles 

![cave](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-cave.png)

Amusez vous à importer ou exporter vos constructions de noeuds ! Node red utilise le raccourci ctrl-i pour importer un fichier ou du texte collé dans le presse-papierhttps://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT

![import](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-import.png)

Copiez dans le presse papier :

[
    {
        "id": "9bf5f6ee.ccc2",
        "type": "mqtt in",
        "z": "933aac79c0fce8c5",
        "name": "/SonOffExp/DHT/temperature",
        "topic": "/SonOffExp/DHT/temperature",
        "qos": "2",
        "datatype": "auto",
        "broker": "f7d42a6a.f2773",
        "nl": false,
        "rap": false,
        "inputs": 0,
        "x": 200,
        "y": 120,
        "wires": [
            [
                "b1343d9f.f02ec8",
                "f64e044.1503c78"
            ]
        ]
    },
    {
        "id": "9ddeed13.933398",
        "type": "mqtt in",
        "z": "933aac79c0fce8c5",
        "name": "/SonOffExp/DHT/humidity",
        "topic": "/SonOffExp/DHT/humidity",
        "qos": "2",
        "broker": "f7d42a6a.f2773",
        "inputs": 0,
        "x": 210,
        "y": 180,
        "wires": [
            [
                "1afa6a4d.750416"
            ]
        ]
    },
    {
        "id": "c1e829f1.f8da48",
        "type": "mqtt out",
        "z": "933aac79c0fce8c5",
        "name": "/SonOffExp/gpio/12",
        "topic": "/SonOffExp/gpio/12",
        "qos": "",
        "retain": "",
        "broker": "f7d42a6a.f2773",
        "x": 510,
        "y": 240,
        "wires": []
    },
    {
        "id": "f64e044.1503c78",
        "type": "debug",
        "z": "933aac79c0fce8c5",
        "name": "",
        "active": false,
        "tosidebar": true,
        "console": false,
        "tostatus": false,https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM
        "complete": "payload",
        "x": 510,
        "y": 60,
        "wires": []
    },
    {
        "id": "f664bc30.e2369",
        "type": "ui_switch",
        "z": "933aac79c0fce8c5",
        "name": "GPIO 12",
        "label": "GPIO 12",
        "tooltip": "",
        "group": "a8eec00.2bc294",
        "order": 0,
        "width": 0,
        "height": 0,
        "passthru": true,
        "decouple": "false",
        "topic": "",
        "style": "",
        "onvalue": "1",
        "onvalueType": "num",
        "onicon": "",
        "oncolor": "",
        "offvalue": "0",
        "offvalueType": "num",
        "officon": "",
        "offcolor": "",
        "x": 260,
        "y": 240,
        "wires": [
            [
                "c1e829f1.f8da48"
            ]
        ]https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation
    },
    {
        "id": "b1343d9f.f02ec8",
        "type": "ui_gauge",
        "z": "933aac79c0fce8c5",
        "name": "Gauge : Température",
        "group": "a8eec00.2bc294",
        "order": 0,
        "width": 0,
        "height": 0,https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM
        "gtype": "gage",
        "title": "Température DHT22",
        "label": "ESP Easy - MQTT",
        "format": "{{value}}°C",
        "min": 0,
        "max": "50",
        "colors": [
            "#66ccff",
            "#ff8000",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "className": "",
        "x": 480,
        "y": 120,
        "wires": []
    },
    {
        "id": "1afa6a4d.750416",
        "type": "ui_gauge",
        "z": "933aac79c0fce8c5",
        "name": "Gauge : Humidité",
        "group": "a8eec00.2bc294",
        "order": 0,
        "width": 0,
        "height": 0,
        "gtype": "gage",
        "title": "Humidité DHT22",
        "label": "ESP Easy - MQTT",
        "format": "{{value}}",
        "min": "20",
        "maxhttps://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation": "50",
        "colors": [
            "#66ccff",
            "#ff8000",
            "#ca3838"
        ],
        "seg1": "",
        "seg2": "",
        "className": "",
        "x": 490,
        "y": 180,
        "wires": []
    },
    {
        "id": "f7d42a6a.f2773",
        "type": "mqtt-broker",
        "name": "pi0",
        "broker": "192.168.1.90",
        "port": "1883",
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "compatmode": false,
        "protocolVersion": "4",
        "keepalive": "0",
        "cleansession": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "willMsg": {},
        "sessionExpiry": ""
    },
    {
        "id": "a8eec00.2bc294",
        "type": "ui_group",.https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT
        "name": "Bureau",
        "tab": "4988bdbb.4732e4",
        "order": 1,
        "disp": true,
        "width": "6",
        "collapse": true
    },
    {
        "id": "4988bdbb.4732e4",
        "type": "ui_tab",
        "z": "933aac79c0fce8c5",
        "name": "Ecran Principal",
        "icon": "home",
        "order": 2
    }
]



## visualisation d'information par Domoticz

La console Domoticz donne les informations brutes de tous les objets créés (devices)

![fred](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-fred.png)

Pour aller plus loin, amusez vous à ajouter home assistant, Domoticz, des sondes de lecture de la consommation électrique comme OWL : [Connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation) 


1. [des objets connectés](#objets)
1. [ Lire-sa-consommation-avec-un-module-PZEM](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
1. [ Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
1. [un répéteur wifi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [les logiciels de domotique](#automatismes)
1. [Pour aller plus loin pour connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)


[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)





