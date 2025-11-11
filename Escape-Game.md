8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

<img width="398" height="573" alt="image" src="https://github.com/user-attachments/assets/c143d130-faed-4d82-ba4c-32a8d4e41677" />


12 bouteilles doivent être placées sur 12 tables pour ouvrir un coffret en résolvant des énigmes ! Comment lire à distance la position des bouteilles sur chaque table ? Pour cela, nous avons placé une puce RFID sur chaque bouteille. La puce RFID est très courante : elle équipe certaines cartes sans contact ou sert d'antivol. 

<img width="585" height="336" alt="image" src="https://github.com/user-attachments/assets/523a1229-69f3-41cf-aaa7-5e46bf14424b" />

Les invités doivent trouver des indices disposés sur une table centrale. Un [serveur WIFI](https://github.com/arnaudrco/exemples/wiki/Serveur-WIFI) a aussi été mis en place pour centraliser les réponses 


# [Boitier en impression 3D](https://github.com/arnaudrco/exemples/wiki/Impression-3D#escape-game)

il manquait un superbe boitier réalisé avec un fil assorti bleu et vert ; c'est fait ! 

Lire aussi [Openscad](https://github.com/arnaudrco/exemples/wiki/Impression-3D-Openscad)

# version prototype


https://github.com/user-attachments/assets/b46c3441-e761-4d3e-9b43-fa6b90ea281d


Il reste à réaliser les boîtiers. Détecteur de puce RFID pour l'escape game. 

<img width="435" height="462" alt="image" src="https://github.com/user-attachments/assets/23bd19c6-5627-4df7-a4d0-77baefad6492" />



# Circuit imprimé

La première maquette a été faite sur une planche "breadboard" sans soudure et n’était pas très résistante pendant le transport jusqu'au lieu de l'escape game ; une fois la maquette de test validée et pour avoir un ensemble compact , le jeu a été réalisé avec un circuit imprimé à souder ( à gauche ) et monté sur deux niveaux ( micro-contrôleur et détecteur RFID à droite ).

![image](https://github.com/user-attachments/assets/7fa94a1d-dbae-46f5-9566-2171fdd9c8e3)

J'ai utilisé un logiciel de dessin de circuit KICAD. Les fichiers de réalisation (Gerber) sont ici

https://github.com/arnaudrco/exemples/blob/main/RFID2.zip

KICAD a été difficile à prendre en main ; j'ai été aidé par Gilles pour réaliser en moins d'une semaine le circuit (PCB )

![image](https://github.com/user-attachments/assets/2c974783-f800-4ad8-aaf3-11867a1f38a3)


# Code informatique

Le logiciel doit reconnaître une carte RFID unique. Je stocke son numéro en mémoire permanente ( mémoire flash ) ; une procédure secrète stocke le numéro en jouant sur les 2 boutons "BOOT" et "RESET" du contrôleur esp. La méthode pour enregistrer un code RFID ("nuid") en suivant le code couleur de la LED :
* appui court sur RESET => BLEU
* appui long sur BOOT => BLANC
* la première carte présentée => VERT

Code informatique ici https://github.com/arnaudrco/exemples/tree/main/escape-led-neo-prom


# Préparer un escape game RFID. 

Nous nous amusons à réaliser sans soudure et sans programmation un lecteur de puce.

Il nous faut un mini lecteur de carte tout prêt très économique RC522, une carte sans soudure, un microprocesseur esp et un peu de fil électrique. Voici le lecteur de carte utilisé

![image](https://github.com/user-attachments/assets/0945aa65-f687-4d1c-b45d-95128dc42490)


https://user-images.githubusercontent.com/90700891/209952272-8dfb06a0-b46a-41f5-b134-6bbaebf8358a.mp4 téléchargeable https://github.com/arnaudrco/exemples/blob/main/escape/nuid.mp4

avec un afficheur, je lis les 4 premiers chiffres "C353" du code de ma carte à puce

https://user-images.githubusercontent.com/90700891/210054100-5fdac388-481e-4cea-9b9a-120b6ab9bbad.mp4


# lecteur RFID

![image](https://user-images.githubusercontent.com/90700891/209951186-15e03d81-cc04-434a-a941-f268226835f3.png)

Nous utilisons un lecteur de carte RFID : à chaque fois qu'il détecte une nouvelle carte il affiche son numéro d’identification "nuid"

![image](https://user-images.githubusercontent.com/90700891/209951035-87741fa1-bd91-4b51-86c9-b8bd6b2fdbda.png)

Le lecteur se branche sur un esp 8266 sur le port (D5 D6 et D7 sont fixés par le port SPI de communication) et en choisissant D1 et D2 pour RST et SS

 * RST/Reset   D2 dupond blanc
 * SPI SS/SDA  D1 dupond noir
 * SPI MOSI    D7 fil jaune
 * SPI MISO    D6 fil noir
 * SPI SCK     D5 fil vert

voici le code pour lire le numéro unique d'identification de la carte NUID [ici](https://github.com/arnaudrco/exemples/blob/main/escape/nuid/nuid.ino)

# lecteur RFID avec affichage 

![image](https://user-images.githubusercontent.com/90700891/210053979-192c4a90-a3b2-4023-9475-f56f3646b331.png)


Amusons nous à lire les 4 premiers chiffres du code : nous utilisons un petit afficheur à 7 segments qui se branche directement sans soudure  en reliant CLK et DIO 

CLK sur D3

DIO sur D4

La bibliothèque est [ici](https://github.com/arnaudrco/exemples/blob/main/escape/TM1637-master.zip) : nous utilisons la fonction showNumberHexEx(0xffff) ; elle affiche directement en hexadécimal le nombre FFFF 

# lecteur RFID avec affichage du numéro de la bouteille

Avec un peu de programmation cette fois, vous devez remplacer les codes nuid des puces posés sur les bouteilles par ceux de vos puces RFID ; j'ai rempli les codes avec 4 chiffres mais vous pouvez remplir les 8 chiffres

     #define BOUTEILLE1 0xC353
     #define BOUTEILLE2 0x518A
     #define BOUTEILLE3 0x51FF

https://github.com/arnaudrco/exemples/blob/main/escape/nuid-tm1637-record/nuid-tm1637-record.ino

# lecteur RFID avec MQTT 

Pour ceux qui aime programmer, un logiciel tout prêt est disponible ici https://www.hackster.io/270906/mqtt-based-event-management-using-esp8266-and-rfid-678c54

![image](https://user-images.githubusercontent.com/90700891/209915644-08ac206f-b7f1-4f9c-b497-90cc9a0868a6.png)

Avec le protocole [MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT) je peux vérifier que 12 objets sont bien placés 

# lecteur RFID avec MQTT avec Tasmota

Nous allons maintenant réaliser un lecteur à distance sans programmer ; je lis à distance le code C353E4CD de ma bouteille sans fil et sans écrire une seule ligne de code ; Tasmota affiche directement le code nuid et l'envoie avec le protocole MQTT si je veux

![image](https://user-images.githubusercontent.com/90700891/210111418-8c356974-a288-4e4a-9c6e-c00fc4e819b2.png)

amusez vous à installer Tasmota

https://tasmota.github.io/install/

![image](https://user-images.githubusercontent.com/90700891/210094839-22e419d3-6c56-42df-b023-f1ea5ce73516.png)

Pour avoir une version incluant le lecteur RFID, j'ai recompilé le firmware avec les options suivantes 

     #define USE_SPI                         // Hardware SPI using GPIO12(MISO), GPIO13(MOSI) and GPIO14(CLK) in addition to two user selectable GPIOs(CS and DC)
     #define USE_RC522                       // Add support for MFRC522 13.56Mhz Rfid reader (+6k code)
     #define USE_RC522_DATA_FUNCTION         // Add support for reading data block content (+0k4 code)
     #define USE_RC522_TYPE_INFORMATION      // Add support for showing card type (+0k4 code)

Pour ceux qui veulent enregistrer avec une commande linux le firmware https://github.com/arnaudrco/exemples/blob/main/escape/tasmota.bin

     esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 tasmota.bin

Les deux entrées D1 et D2 du lecteur (RC522) sont à déclarer dans le menu configuration ; les 3 autres entrées (SPI) ont été automatiquement remplies sans que je ne fasse rien.

![image](https://user-images.githubusercontent.com/90700891/210110670-cbf4b481-dcd7-439a-bb55-b90f2951f702.png)

Tasmota affiche le code nuid toutes les 5 secondes environ sur la console 

![image](https://user-images.githubusercontent.com/90700891/210110599-4e7abcc8-f599-41fe-a8e8-5d3c914cdbcd.png)

Note : pour les utilisateurs ayant une installation de domotique sur un PC ou un serveur, j'utilise  [MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)

     mosquitto_sub -d -t "#" 

Je note l'adresse RC522UID dans la configuration MQTT

![ttt](https://user-images.githubusercontent.com/90700891/210176475-3a67a34e-b043-467b-b913-05646500a477.png)

le serveur mosquitto envoie alors les informations RFID automatiquement

     Client mosqsub|8393-orangepion received PUBLISH (d0, q0, r0, m0, 'tele/tasmota_552FD8/RC522UID/SENSOR', ... (87 bytes))

Je reçois alors les informations de la puce "C353E4CD" lorsque je l'approche du lecteur

{"Time":"2023-01-01T16:32:13","RC522":{"UID":"C353E4CD","Data":"","Type":"MIFARE 1KB"}}

# lecteur RFID avec MQTT avec Home Assistant

avec EspHome, une version avec le lecteur RFID existe https://esphome.io/components/binary_sensor/rc522.html ( pas encore testé )

voici le code pour afficher le numéro unique d'identification de la carte NUID [ici](https://github.com/arnaudrco/exemples/blob/main/escape/nuid-tm1637/nuid-tm1637.ino)

# références KICAD

merci à Chris pour la liste des tutos https://github.com/anumby-source/tutoriels/blob/main/Kicad.md

![image](https://github.com/user-attachments/assets/f48d4a57-392c-465e-be34-aa0f6ca66468)

Je recommande la fiche https://geii.educlibre.net/er_cao/fichiers/td1/TD1%20-%20Fiche%20m%C3%A9thodologique%20-%20KiCad%205.pdf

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

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)