8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/). 

https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), sans ou avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique.

# Savoir communiquer

<img width="224" height="244" alt="image" src="https://github.com/user-attachments/assets/fcfb440b-a8f5-44a0-a2cb-2f76932e3b80" />

Laura, j’aurai tant à apprendre de toi
Tous ces mots tendres qu’on sait
Moi je ne les sais pas

Savoir communiquer n'est pas facile ; LoRA aussi est française ; nous avons la chance d'avoir un bon réseau fibré


| NIVEAU | commentaire |
| --- | --- |
| LORA | couche "radio" indispensable ; essais à faire en 868 et 433 MHz avec 4 modes de communication  |
| MESH | produits mondialement reconnus,  pas de recherche associée : il faut rester sur les réglages |
| RETICULUM | complexe, repose sur 1 inventeur principalement, multibande, prometteur |
| FRUGAL | Pi maitrisé grace à Jean Pierre ; nrf52480 prometteur |


<img width="652" height="356" alt="image" src="https://github.com/user-attachments/assets/0f7a7642-d458-4eb3-84cf-11a2c81d71cc" />

[Présentation](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/2026%2005%2019%20Pr%C3%A9sentation%20Lora%20par%20Arnaud.pdf)

Article https://www.anumby.org/batir-avec-lora-un-nouvel-internet/

# Analyseur de fréquence

avec LORA, je peux m'amuser à faire de la radio et étudier la propagation, faire des communications à distance en utilisant le protocole LORA , contribuer à la recherche sur la construction d'un nouveau réseau décentralisé

<img width="508" height="275" alt="image" src="https://github.com/user-attachments/assets/a7b63ead-525b-4cf2-b2d4-a169933ee5df" />

https://medium.com/@androidcrypto/build-a-lora-frequency-analyzer-with-esp32-development-boards-475a1fb57eb2

Avec de la chance 200 km de portée  https://gaulix.fr/propagation-une-sympathique-invitee/

<img width="322" height="385" alt="image" src="https://github.com/user-attachments/assets/070e9abd-5780-44cc-be70-4ff8e180fed9" />


le grand réseau de vidéosurveillance iranien, équipé avec un logiciel de reconnaissance faciale russe, a été piraté ! Un réseau sans internet fonctionne avec Reticulum, Meshcore ou Meshstatic. 

LORA est maintenant bien connu, documenté, avec des principes clairs ; ce n'est plus un sujet de recherche en tant que tel ; monter une architecture autour de cette technologie est par contre l'objet d'une intense compétition pour avoir des communications décentralisées.

Cela a mal commencé ! Fred a été très décu par son module tout fait, reposant sur meshstatic mondialement répandu .. mais sans personne autour pour communiquer ; nous avons acheté d'autres modules équivalents sans succès puisqu'il nous manquait l'infrastructure réseau ; par contre monter une simple radio LORA est amusant ; avec LORA, je redécouvre les avantages du partage "peer to peer" en réalisant mon propre réseau : ici avec 2 modules LORA posés cote à cote ; je peux lire l'atténuation du parcours "RSSI" ; ici pour les essais de communication chacun envoie son compteur 80, 81 pour l'un 90, 91 pour l'autre

<img width="564" height="680" alt="image" src="https://github.com/user-attachments/assets/27eb234a-cfa8-44e8-b6f2-c03dced6c77d" />

LORA a plusieurs modes de transmission : pour un "broadcast" à longue distance : les radio-amateurs ont le Protocole KISS ; en utilisant l'adresse 0 ( je reçois tous les messages ) et -1 ( FF FF FF FF ) : je communique sur l'ensemble du réseau 

<img width="460" height="239" alt="image" src="https://github.com/user-attachments/assets/2be79c1f-0224-4682-9a5b-d83cff976335" />

Ouvrez une interface série à 9600 bauds comme celle d'arduino ; régler 9600 et "CR NL"

<img width="728" height="245" alt="image" src="https://github.com/user-attachments/assets/ae85bebf-dbf8-4d02-b974-d777a18d0e45" />

pour entrer en mode communication "AT" , taper "+++"

<img width="338" height="342" alt="image" src="https://github.com/user-attachments/assets/a885531f-0115-4d3e-8237-a79cfdddef3a" />

Vous recevez ce qu'envoie la balise 

<img width="262" height="92" alt="image" src="https://github.com/user-attachments/assets/38f024ef-ebe0-4bc4-a5ed-329e446086d4" />

avec une interface série, quelques commande "AT"

<img width="557" height="507" alt="image" src="https://github.com/user-attachments/assets/2dc8d234-c935-4dc4-9fe8-c0b99f35ac01" />

Pour modifier , ajouter "=8" ou "8" 

    AT+SF 8

Pour un module en 868 MHz 

    AT+SF=8
    AT+CR=1     # Coding Rate 4/5
    AT+IPR=9600 # Baudrate UART
    AT+W=21,868 # Fréq 868.0 MHz
    AT+SAVE     # Sauve en EEPROM
    AT+RESET    # Redémarre

Et voila ! SF (Spreading Factor) passe à 8 ; amusez vous a jouer sur les paramètres pour augmenter la distance de transmission au détriment de la rapidité : en lançant sur un LR02

    AT+HELP

<img width="259" height="297" alt="image" src="https://github.com/user-attachments/assets/8eafc094-3d89-4466-a015-67e64b093549" />

Réponse pour un LR22

<img width="252" height="279" alt="image" src="https://github.com/user-attachments/assets/167316a7-bb84-40d2-8412-7534353916b3" />

Les modules n'ont pas les même paramètres. Bon courage : il existe un peu de documentation pour DX-SMART par exemple

https://github.com/DX-SMART/LoRaModule/blob/main/DX-LR01%2602-900Mhz%20Development%20%26%20User%20Information.rar

## les différents modules du commerce

Comment réaliser des kits de communication radio LORA ? En bas de gauche à droite LR02 en 400 et 900 MHz, LR22 , LR30 ( montage pro pour RETICULUM ) LR32 acceptant 400 jusqu'à 900. Rangée du haut les interfaces de communication sur USB ( série UART et récupération d'un UART pour esp01 ) et la balise esp8266 qui émet toutes les 3 secondes et reçoit les messages sur écran OLED

<img width="1058" height="642" alt="image" src="https://github.com/user-attachments/assets/81f3f28e-846b-4cee-aef6-aa017cb1167a" />

communication RX TX (UART)

<img width="748" height="334" alt="image" src="https://github.com/user-attachments/assets/e51ac822-2126-429b-aaaf-e40234630d95" />

les modules du commerce ont une interface non standards ; le module LoRa UART DX-LR32 repond à la commande AT par "OK

    OK
    +MODE=0
    +CHANNEL=41
    +POWE=22
    +MAC=ff,ff
    +BAUD=3
    +SLEEP=2

##  interface Python

Comment envoyer et recevoir des messages ? Tous les modules LORA utilisant une interface serie "UART" ne sont pas identiques. J'ai commencé un script utilisable sous Thonny avec l'interface graphique tkinter

<img width="567" height="281" alt="image" src="https://github.com/user-attachments/assets/5448b3cf-ca0a-4d0c-a496-c97b5c901071" />

Pour ajouter la prise en compte des commandes AT

<img width="565" height="412" alt="image" src="https://github.com/user-attachments/assets/a233f46f-4f33-4498-9476-87d4b655063b" />

[SCRIPT](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/script.py)

# kit tout fait

il existe des kits (xiao avec sx 1262)

<img width="313" height="292" alt="image" src="https://github.com/user-attachments/assets/f04f29e7-5490-43a9-bbc3-040efb7b8931" />

un bouton "loader"

<img width="661" height="336" alt="image" src="https://github.com/user-attachments/assets/8192c606-2f62-4d2a-a650-7caa57c3bb25" />

le module radio est monté sur le dessus

<img width="275" height="337" alt="image" src="https://github.com/user-attachments/assets/a5ad5ad5-6ba0-45cd-a8ab-f704433c10a3" />


l'antenne livrée en standard est médiocre ;  il est vraiment miniature : moins de 2 cm de coté 

<img width="704" height="432" alt="image" src="https://github.com/user-attachments/assets/61ea804c-e3f8-4754-8ea3-9b69d93b98b2" />

https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html

# Comprendre LORA avec une réalisation simple

## sans programmation

comment avoir une installation minimale LORA indépendante des évolutions de matériel et de logiciel ? Les constructeurs ne sont pas raisonnables :  la prise en charge d'un récepteur/emetteur HELTEC V2 n'est plus prise en charge depuis la sortie de la version V3 et V4 ; des améliorations des surcouches de réseau "mesh" rendent obsoletes les matériels précédents ; voici un dispositif contenant le protocole LORA avec une simmple communication vers le controleur à deux fils ( rx/tx )

## avec une LED

Bip bip avec un flash de 10 ms pour chaque réception d'un caractère ! en utilisant 2 modules LORA et 2 esp8266, voici de quoi s'amuser ! Si j'appuie sur le bouton reset sur un des modules, la LED s'allume sur l'autre module

le code reçoit et renvoie les caractères  

<img width="249" height="127" alt="image" src="https://github.com/user-attachments/assets/1243caad-d497-4f6e-8850-cde4a907f9bc" />

le montage de mischianti a été simplifié : pas besoin de résistances "pullup" pour mon module 

 * E220         ----- Wemos D1 mini
 * M0         ----- GND
 * M1         ----- GND
 * TX         ----- PIN D2 
 * RX         ----- PIN D3
 * AUX        ----- Not connected
 * VCC        ----- 5v
 * GND        ----- GND

<img width="255" height="283" alt="image" src="https://github.com/user-attachments/assets/cd5335a8-adde-4c18-b92a-ccfc70e17a17" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

## version avec écran

<img width="385" height="509" alt="image" src="https://github.com/user-attachments/assets/7c8755ad-63e5-445e-a0d3-07d9a0d07bb8" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

## version avec écran et interface PC

<img width="898" height="677" alt="image" src="https://github.com/user-attachments/assets/85841be1-73f6-4769-a336-90784f87b483" />

Attention, les broches M0 et M1 des modules E220 doivent être à 0V ; avec un [script](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/E220.py) python pour lire sur USB

<img width="175" height="189" alt="image" src="https://github.com/user-attachments/assets/11568f0e-b1d4-42e1-9e81-86f534c062b6" />

# essai Mesh à Chateauroux

<img width="443" height="128" alt="image" src="https://github.com/user-attachments/assets/b2f658b5-30cc-45f2-9d51-b9ef043a55c1" />

l'appareil est à base esp32 S3 ; je vais pouvoir communiquer !

<img width="483" height="397" alt="image" src="https://github.com/user-attachments/assets/0eeab12e-2934-42ea-b756-cff31926f9c6" />


# commencer avec LORA

## modules LORA

Cela parait complique de faire un réseau ; le matériel est simple ; les modules LORA sont très économiques comme le XL 1262 avec un choix des fréquences 433 MHz ( comme pour les télécommandes de garage ) 868 ( une bande ouverte en Europe ISM )

<img width="253" height="252" alt="image" src="https://github.com/user-attachments/assets/37f9b7f1-ca02-4e3b-999f-eb8266ca013c" />

## bande de fréquence 

<img width="694" height="204" alt="image" src="https://github.com/user-attachments/assets/a2820650-6c86-4c70-a646-629a8384d860" />

http://workig.free.fr/ch08s06.html

Faire un réseau complet avec meshtastic ou Gaulix :  

* Envoyer des messages au travers d'un réseau présente des difficultés s'il n'a pas beaucoup de "noeuds" 
* meshtactic ne prend pas en charge que les dernières versions commerciales : HELTEC V2 disparait au profit des versions V3 et V4 
* les surcouches de chiffrages sont sélectives ( Gaulix a une carte d'abonnés peu fournie ... ) 

la prise en main de LORA m'a semblé plus simple. Mes conseils

<img width="339" height="148" alt="image" src="https://github.com/user-attachments/assets/6e98c5f2-99ab-4ae3-8b09-f076f488ba49" />


* connaitre la propagation et faire un bilan de la chaine globale emetteur/récepteur en revenant à de la physique simple
* ajouter le chiffrage une fois le réseau local mieux connu
* ne pas hésiter à tester plusieurs solutions 433 MHz, 868, Zigbee ... 

<img width="800" height="455" alt="image" src="https://github.com/user-attachments/assets/0740ef2f-4396-43b1-b3bc-96ecba2c8a26" />

https://hackaday.com/2018/10/19/which-wireless-is-right-wireless/

# mode TTY

certaines versions de modules LORA sont directement en TX/RX ( comme le E220-900T22D ). Pour LINUX, les interfaces arduino ou Thonny ont des consoles pour faire apparaitre le texte ; screen est très bien

    sudo apt install screen
    screen /dev/ttyUSB0 115200

# LORA programmé en python


## avec un pico et un module LORA en mode TX/RX 

<img width="399" height="560" alt="image" src="https://github.com/user-attachments/assets/68a2ef64-c237-45b5-8669-5568caec18f3" />

code [ICI](https://github.com/arnaudrco/exemples/blob/main/lora.py)

<img width="636" height="243" alt="image" src="https://github.com/user-attachments/assets/95f66c7b-80b6-47d6-bfc1-cd058cb00158" />

### branchement LLCC68

<img width="721" height="322" alt="image" src="https://github.com/user-attachments/assets/879380b8-4c28-4bd2-a9ab-e54dff3e0bc7" />


https://domoticx.net/docs/lora-communication-advanced/

## avec un esp

<img width="743" height="510" alt="image" src="https://github.com/user-attachments/assets/f1180e82-3994-4e0d-9cb8-57dba62aed66" />

https://github.com/xreef/EByte_LoRa_E220_micropython_library



# Création d'un point d'accès

Gateway installé à Orsay avec un module du commerce TENSTARS économique ; pas facile de la programmer avec meshtastic directement ; mais TENSTARS est une copie de HELTEC v2 qui est encore dans la liste de matériels officiels


<img width="638" height="441" alt="image" src="https://github.com/user-attachments/assets/da90ab60-4d8a-488d-965a-60fcbb6adeef" />

## firmware

<img width="442" height="513" alt="image" src="https://github.com/user-attachments/assets/9f787e7a-6d27-478e-9bec-e2a3a0d19ecb" />


méthode avec esptool 

    esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash -z 0x0 firmware.factory.bin

[CODE](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/firmware.factory.bin)

https://github.com/eeEUSERee/meshtastic_heltecv2

méthode plus simple en entrant l'adresse 

    https://flasher.meshtastic.org/

<img width="1224" height="635" alt="image" src="https://github.com/user-attachments/assets/32d292f7-7a65-4624-bf16-91537169ccfe" />

une fois flashé

<img width="810" height="691" alt="image" src="https://github.com/user-attachments/assets/1424fb47-1c15-458f-ba72-546398de695e" />


## test de connexion

### USB

<img width="474" height="428" alt="image" src="https://github.com/user-attachments/assets/f5b17c4c-90ce-49c4-b2e2-bf1b8fb48ce6" />

Avec le navigateur Brave je branche sur USB mon module

    https://client.meshtastic.org/nodes

###  bluetooth

En BLE, code pin : 123456

<img width="235" height="260" alt="image" src="https://github.com/user-attachments/assets/3dd6ae76-6b32-4b60-914f-030d1f583dcf" />



# Une invention française

<img width="300" height="82" alt="image" src="https://github.com/user-attachments/assets/02a5c465-bb0c-4d24-a4b0-7821d0bd515c" />

LoRa (Long Range) : En 2009, deux ingénieurs français développent à Grenoble le transport des données sur une très longue distance en consommant un minimum d’énergie avec une technique de modulation à étalement de spectre ordinairement utilisée pour les sonars maritimes. 



# carte du réseau

<img width="237" height="209" alt="image" src="https://github.com/user-attachments/assets/360b4d99-c5ff-4f6c-84bb-b0d398561dde" />

https://wiki.mesh-idf.fr/fr/Carte/Carte

Message de Fred : des appareils qui utilisent Lora pour créer un réseau meshtastic. C'est plutôt pas mal car en achetant un simple modem à 20 € qui se branche sur le téléphone ou un device complet pour 30 € (cardputer adv) à 70 € (lilygo t deck), on peut échanger des messages individuellement ou en groupe, sans avoir aucun abonnement ni opérateur ! On recrute donc comme un opérateur mais gratuit et libre

<img width="219" height="253" alt="image" src="https://github.com/user-attachments/assets/a8195f31-5a7e-4f27-976b-5cce7ec15125" />

# [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)


# Comprendre LORA

<img width="748" height="334" alt="image" src="https://github.com/user-attachments/assets/f3abdbf5-e731-48d7-ad29-4f3ef1ddc2ff" />


comment envoyer un message ? j'utilise l'adresse pour choisir mon destinataire  

montage avec un esp32

<img width="271" height="226" alt="image" src="https://github.com/user-attachments/assets/eba06a5e-e710-4829-8f9e-b3dfbc799734" />


E220-900T22D

    E220 TXD → ESP32 RX2 (GPIO16)

    E220 RXD → ESP32 TX2 (GPIO17)

    E220 AUX → GPIavecO25 (ou autre GPIO libre)

    E220 M0 → GPIO26

    E220 M1 → GPIO27

    E220 VCC → 3,3 V (ou 5 V si ton module l’accepte)

    E220 GND → GND

on peut même utiliser un ancien ESP8266

<img width="616" height="298" alt="image" src="https://github.com/user-attachments/assets/9f4d29bb-81fe-49c7-9e0f-318bc0d3b770" />

https://mischianti.org/ebyte-lora-e220-llcc68-device-for-arduino-esp32-or-esp8266-specs-and-basic-use-1/

## réseau LORA

* End Points: Des cartes électroniques avec des modules LoRa et un/des capteurs
implémentés. Ces cartes sont localisées à distance. cette distance peut varier de 20km
en zone rurale à 1km en zone urbaine
* LoRa Gateway : Les passerelles ou antennes reçoivent les données du module radio
LoRa puis les transfèrent sur un système de raccordement. Cette partie du réseau LoRa
peut être Ethernet ou tout autre type de télécommunication avec ou sans fils
* Server : Le serveur du réseau LoRa gère le flux de données arrivant des antennes
(Gateway). Le serveur agit pour éliminer les paquets dupliqués et adapte le débit des
données.
* PC distant : Un ordinateur peut contrôler les actions des modules radios ou rassembler
leurs données, le réseau LoRa étant quasi-transparent

<img width="1371" height="365" alt="image" src="https://github.com/user-attachments/assets/561436ec-aa75-4023-bc3f-e5ac646e2ea7" />

# références

## antennes

<img width="552" height="491" alt="image" src="https://github.com/user-attachments/assets/45231419-165d-49d9-8023-40e8808f909f" />

https://wiki.mesh-idf.fr/fr/Antennes/Antennes

* Privilégier les antennes accordées : Les antennes large bande (dites “wideband”) sont rarement optimales. On privilégiera au contraire une antenne précisément accordée à la fréquence utilisée (868 MHz en Europe).
* Tenir compte de l’environnement radio : En zone urbaine, les bruits électromagnétiques et la pollution radio liés au GSM (notamment autour de 900 MHz) peuvent réduire fortement les performances. Bien choisir son emplacement et éviter les zones saturées est primordial.
* Utiliser des filtres adaptés (saw & cavités) : Un [filtre SAW](https://www.passion-radio.fr/ism/868-saw-830.html) est vraiment utile en milieu urbain, il agit comme une barrière sélective qui ne laisse passer que la fréquence utile, un peu comme un tamis très fin qui retient tout ce qui est hors bande. Un résonateur ou un filtre cavité pour séparer proprement les signaux TX/RX et réduire l’impact des perturbations parasites est pertinent dans certains rôles d’infrastructure tel que relais répéteur.
* Soigner les câbles et connectiques : Les pertes dues à des câbles bas de gamme ou trop longs peuvent anéantir tout gain théorique de l’antenne. Toujours choisir des câbles de qualité, blindés, et limiter au maximum la longueur. Quand c’est possible, il vaut mieux rapprocher le nœud Meshtastic de l’antenne plutôt que l’inverse.
* Trouver le bon compromis de gain :
* Pour le maillage de proximité, on préférera une antenne à faible gain omnidirectionnelle, qui couvre uniformément dans toutes les directions.
* Pour l’interconnexion longue distance, une antenne à plus fort gain, de type directive (Yagi ou panneau), sera plus adaptée afin de concentrer l’énergie dans une direction précise.

https://www.la-resilience.fr/2025/09/meshtastic-usages-avances-3-4/

## outils Rtl-sdr



<img width="756" height="349" alt="image" src="https://github.com/user-attachments/assets/1989e289-755f-400b-8075-e5c496af3c5f" />

à lire sur https://osmocom.org/projects/rtl-sdr/wiki/Rtl-sdr

# tests

https://valentin-saugnier.fr/article/bidouille/scanner-wifi-aprs-lora-ttgo-esp32/

<img width="933" height="735" alt="image" src="https://github.com/user-attachments/assets/9a56ab11-172a-4e80-a439-1a4559a0ca58" />


# références


##  LORA et LibreMesh

<img width="294" height="171" alt="image" src="https://github.com/user-attachments/assets/ec5bc24b-05e6-44af-bf02-88f33be9a9bf" />

reportage sur Arte https://youtube.com/watch?v=UTWrq_nS56A 

<img width="807" height="405" alt="image" src="https://github.com/user-attachments/assets/e25ddfd1-6a58-4ad6-a2c5-17133b152627" />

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

