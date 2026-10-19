Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)



# Afficher des données par MQTT 

![test](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/esp.png)

Amusez vous à réaliser un réseau sans logiciel de domotique avec MQTT, sans PC et sans smartphone. Avec un esp et un afficheur OLED, je récupère la température d'un capteur distant n'importe ou sur le réseau. Voici un automate pour communiquer entre 2 objets connectés 

![test](https://github.com/arnaudrco/exemples/blob/main/mqtt-dht/mqtt.png)

1) Sur l'objet connecté distant : déclarer dans son protocole MQTT un "topic", par exemple une temperature d'un capteur DHT sur un dispositif SonOff sur le topic "/SonOffExp/DHT/temperature"

2) Sur votre esp, recopier le logiciel pour lire l'information distante publiée sur le topic déclaré dans MQTT_SERIAL_RECEIVER_CH

3) brancher l'écran OLED sur les pins 26, 25 pour  SDA et SCL : l'écran OLED va lire "24" si la température envoyée est de 24°

le code se trouve [ici](https://github.com/arnaudrco/exemples/tree/main/mqtt-dht) ou pour plusieurs topics [ici](https://github.com/arnaudrco/exemples/blob/main/mqtt-double/mqtt-double.ino)

merci à Julio de Bures pour son aide

## échanges d'information par MQTT

Amusez vous à échanger des informations ! Vous utilisez déjà HTTP pour rentrer une adresse sur le réseau. MQTT est beaucoup moins gourmand en ressources que HTTP. L'outil "Message Queue Telemetry Transport"  est très pratique et bien illustré dans [mqtt](https://www.sigmdel.ca/michel/ha/domo/domo_03_fr.html#MQTTinDomoticz) : il va servir pour lire ou écrire  très facilement tous les messages des objets connectés. 

![mqtt](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-mqtt.png)

## Échanger des données MQTT avec un esp

Amusez vous à utiliser un esp pour échanger des messages en utilisant les exemples de la librairie TinyMqtt pour un réseau d'objets à la maison

[simple-broker](https://github.com/hsaturn/TinyMqtt) va échanger des messages avec des objets connectés 

le fonctionnement de MQTT peut se comparer à un journal ( "broker") 
* on s'abonne au journal ( "subscribe") 
* le journal enregistre les évènements et les publient ("publish") 
* tous les objets connectés à MQTT peuvent communiquer avec très peu de ressources informatiques

## Mosquitto

[Mosquitto](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/) va échanger des messages avec des objets connectés 

Mosquitto s'installe sur un petit raspberry 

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

Allez plus loin pour [connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)

# Liens

1. [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
1. [ Lire-sa-consommation-avec-un-module-PZEM](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
1. [ Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
1. [un répéteur wifi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [les logiciels de domotique](https://github.com/arnaudrco/exemples/wiki/Domotique#automatismes)
1. [Pour aller plus loin pour connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

***