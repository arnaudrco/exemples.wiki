Amusez vous à automatiser votre maison ! Il est possible d'acheter une installation de domotique toute faite ; le plus amusant est de la construire pas à pas et à très peu de frais avec des logiciels libres et un peu de matériel ; il est même possible de récupérer du matériel d'occasion pour faire un serveur ; en procédant de façon progressive nous allons voir notre installation s'agrandir rapidement, nous comprendrons les mécanismes en jeu : nous allons créer des **objets connectés** qui seront intégrés dans un **réseau de communication** et jouer avec les **automatismes** des échanges de messages, de visualisation ou de commandes des appareils !

Sommaire:

1. [des objets connectés](#objets)
1. [un réseau de communication](https://github.com/arnaudrco/exemples/wiki/reseau)
1. [les automatismes](https://github.com/arnaudrco/exemples/wiki/automatismes)
1. [Une-lampe-connectée-LED-multicolore](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [Connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

***
anumby : [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [jouets](https://github.com/anumby-source/jouets/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) arnaudrco : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [visio](https://github.com/arnaudrco/visio/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) Ateliers Numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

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

Tasmota est très pratique pour relier des capteurs et les visualiser. Amusez-vous à connecter la sonde ampèremétrique pzem avec ses broches RX et TX sur une prise USB ou un module connecté

![pzem](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-pzem.png)

# reseau

Amusez vous à construire votre réseau de communication ! Le réseau domestique avec une box wifi se visualise en entrant l'adresse de sa box. Pour une bbox https://mabbox.bytel.fr/peripherique.html

![box](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-box.png)

La couche réseau contient des adresses xx.xx.xx.xx comme tasmota 192.168.1.65 : amusez vous à taper l'adresse dans un navigateur, vous allez rentrer dans votre objet connecté !

![tasmota](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-tasmota.png)

notre esp tasmota est bavard en fait : si nous ouvrons l'onglet console, les messages envoyés sont lisibles. Nous allons lire ces messages dans la partie suivante : échanges d'information par MQTT

![console](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-console.png)


# automatismes

## échanges d'information par MQTT

Amusez vous à échanger des informations ! Vous utilisez déjà HTTP pour rentrer une adresse sur le réseau. MQTT est beaucoup moins gourmand en ressources que HTTP. L'outil "Message Queue Telemetry Transport"  est très pratique et bien illustré dans [mqtt](https://www.sigmdel.ca/michel/ha/domo/domo_03_fr.html#MQTTinDomoticz) : il va servir pour lire ou écrire  très facilement tous les messages des objets connectés. 

![mqtt](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-mqtt.png)

## Mosquitto


[Mosquitto](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/) va écrire des messages vers des objets connectés 

![Visio](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/mosquitto-out.png)

Mosquitto lit des messages venant des objets connectés

![Visio](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/mosquitto-in.png)

Pour réaliser un banc de test, amusez vous à programmer un lecteur de message mqtt comme mosquitto sur un petit raspberry ou un orange pi en notant son adresse sur le réseau. Une sonde très pratique ! Ce n'est pas facile à lire mais vous avez un suivi de tous les messages reçus par un Orange Pi (orangepion) et 3 objets connectés de relevé de télémesure (tele), de commande de lumière (SonOff) et de capteur placé à la cave (Cave_36) en rentrant une seule ligne de commande

-          mosquitto_sub -d -t "#" 

Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, 'tele/tasmota_91CD9C/SENSOR', ... (213 bytes))
{"TIC":{"ADCO":"041763022391","OPTARIF":"BASE","ISOUSC":25,"BASE":33351347,"PTEC":"TH..","IINST1":1,"IINST2":0,"IINST3":1,"IMAX1":60,"IMAX2":60,"IMAX3":60,"PMAX":4628,"PAPP":460,"HHPHC":"A","MOTDETAT":0,"PPOT":0}}
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/temperature', ... (2 bytes))
20
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/humidity', ... (2 bytes))
22
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/Cave_36/bmp/Temperature', ... (2 bytes))
14
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, 'tele/tasmota_91CD9C/SENSOR', ... (213 bytes))
{"TIC":{"ADCO":"041763022391","OPTARIF":"BASE","ISOUSC":25,"BASE":33351347,"PTEC":"TH..","IINST1":1,"IINST2":0,"IINST3":1,"IMAX1":60,"IMAX2":60,"IMAX3":60,"PMAX":4628,"PAPP":460,"HHPHC":"A","MOTDETAT":0,"PPOT":0}}
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/temperature', ... (2 bytes))
20
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/humidity', ... (2 bytes))
22
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, 'tele/tasmota_91CD9C/SENSOR', ... (213 bytes))
{"TIC":{"ADCO":"041763022391","OPTARIF":"BASE","ISOUSC":25,"BASE":33351347,"PTEC":"TH..","IINST1":1,"IINST2":0,"IINST3":1,"IMAX1":60,"IMAX2":60,"IMAX3":60,"PMAX":4628,"PAPP":460,"HHPHC":"A","MOTDETAT":0,"PPOT":0}}
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/Cave_36/bmp/Temperature', ... (2 bytes))
14
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/temperature', ... (2 bytes))
20
Client mosqsub|2821-orangepion received PUBLISH (d0, q0, r0, m0, '/SonOffExp/DHT/humidity', ... (2 bytes))
22


Les petits "orange pi" ont une très faible consommation avec leur fréquence de travail qui s'ajuste à la charge : ce sont mes préférés

![orange](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-orange.png)

Pour les experts en récupération, un ancien serveur Wyze peut faire un excellente sonde MQTT et faire tourner Domoticz

![wyze](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-wyse.png)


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

Amusez vous à importer ou exporter vos constructions de noeuds ! Node red utilise le raccourci ctrl-i pour importer un fichier ou du texte collé dans le presse-papier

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
        "tostatus": false,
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
        ]
    },
    {
        "id": "b1343d9f.f02ec8",
        "type": "ui_gauge",
        "z": "933aac79c0fce8c5",
        "name": "Gauge : Température",
        "group": "a8eec00.2bc294",
        "order": 0,
        "width": 0,
        "height": 0,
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
        "max": "50",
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
        "type": "ui_group",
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
