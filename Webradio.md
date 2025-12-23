8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

https://github.com/user-attachments/assets/945c3bb9-92b5-4fbe-8e1d-ea5ba34b064a


# Recevoir la radio par internet

La réception de la bande FM est mauvaise ? Vous voulez une "webradio" qui n’existe pas sur DAB+ ? La réalisation est possible pour quelques euros

[comment-ecouter-radio-france](https://www.radiofrance.fr/comment-ecouter-radio-france)


<img width="659" height="300" alt="image" src="https://github.com/user-attachments/assets/6de56067-c9ba-469d-9c38-2c3ac3713c87" />

## adresse URL


Stations France Inter

    https://stream.radiofrance.fr/franceinter/franceinter.m3u8
    https://stream.radiofrance.fr/franceinterlamusiqueinter/franceinterlamusiqueinter.m3u8?

Stations Mon Petit France Inter

    https://stream.radiofrance.fr/monpetitfranceinter/monpetitfranceinter.m3u8

Stations franceinfo

    https://stream.radiofrance.fr/franceinfo/franceinfo.m3u8?

Stations France Culture

    https://stream.radiofrance.fr/franceculture/franceculture.m3u8?

Stations ici

    https://stream.radiofrance.fr/fbchansonfrancaise/fbchansonfrancaise.m3u8?

## construction en cours

<img width="803" height="503" alt="image" src="https://github.com/user-attachments/assets/563072d1-b113-4df3-915e-7a012ba56169" />

Télécharger avant audioI2S le [zip](https://github.com/schreibfaul1/ESP32-audioI2S) avant ; code [testé](https://github.com/arnaudrco/CROUS-micro-python/blob/main/jack.h)

<img width="594" height="360" alt="image" src="https://github.com/user-attachments/assets/dfe13865-6c5a-4aff-8496-ab67b1e28831" />


## logiciel

<img width="670" height="517" alt="image" src="https://github.com/user-attachments/assets/73171380-597b-42af-b751-1974e4cf4b02" />

MAX98357A (sortie haut parleur 3W) ou PCM5102a (sortie jack)

<img width="354" height="216" alt="image" src="https://github.com/user-attachments/assets/396b09ae-e90e-4480-ba76-0d340b9fba5f" />

# Références

Pas facile d'utiliser la sortie série I2S ! Il faut absolument tester cette bibliothèque : elle est géniale et avec un [wiki](https://github.com/schreibfaul1/ESP32-audioI2S/wiki)

https://github.com/schreibfaul1/ESP32-audioI2S

<img width="676" height="107" alt="image" src="https://github.com/user-attachments/assets/10f447ec-ab11-46eb-8fff-f4f9506d7a64" />

https://github.com/arnaudrco/exemples/blob/main/WebRadio_ESP32_2432S028R_P.zip



<img width="493" height="317" alt="image" src="https://github.com/user-attachments/assets/657ab3cf-1375-4c01-a3fb-20fef5d4b56a" />

## montage de l'interface jack ou HP

<img width="460" height="270" alt="image" src="https://github.com/user-attachments/assets/f9488290-c2d2-4169-bfdc-c1dd36e5aee7" />

## câblage  [macsbug](https://macsbug.wordpress.com/2022/08/20/web-radio-esp32-2432s028-i2s/)

Les interfaces I2S sont nombreuses 

<img width="372" height="406" alt="image" src="https://github.com/user-attachments/assets/e191d93b-4513-40eb-9f97-53a2fd038774" />

les fils relient les broches 17, 22

<img width="126" height="215" alt="image" src="https://github.com/user-attachments/assets/d48bbae0-a772-4177-993e-11ae23aff698" />


<img width="498" height="294" alt="image" src="https://github.com/user-attachments/assets/6717ae3a-bf4e-4749-91aa-b38bb39a8678" />

arrière de la carte

<img width="451" height="769" alt="image" src="https://github.com/user-attachments/assets/82d08937-835d-4367-88d0-eb2fdbb8e58e" />

## câblage par le connecteur d'extension

la carte est livrée avec un cable

<img width="52" height="181" alt="image" src="https://github.com/user-attachments/assets/482280c2-6a08-4b24-85cc-1610d35fd007" />

alimentation de la carte jack par le connecteur d'extension

<img width="649" height="451" alt="image" src="https://github.com/user-attachments/assets/1ce6dcc3-d252-4e1e-9fd7-af20e0305eb0" />

de même pour GPOI 27

<img width="649" height="451" alt="image" src="https://github.com/user-attachments/assets/55ffc53f-a51d-4ea4-b25b-68d930aa07df" />

## accès au réseau

mettre à jour le SSID dans le fichier WebRadio_ESP32_2432S028R_P.ino

<img width="207" height="47" alt="image" src="https://github.com/user-attachments/assets/90c04e22-d4ef-4927-8a71-05e45f5e3307" />


SSID = "SFR_ED28"         # Enter your WiFi name
PASSWORD = "gletipopotheinixo0tt"     # Enter your WiFi password

# Comprendre le fonctionnement

## matériel

Le montage est difficile : il remplace les anciens montages avec un "gros" rasberry ; suppose d'avoir suffisamment de mémoire et un convertisseur ; très économique. Je propose de tester d'abord le convertisseur (I2S) en fin de page ; avec l'ajout d'une mémoire rapide ([PSRAM](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)), le son est "stocké" et la restitution plus fluide 

### RAM "[psram](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)"

Pas facile de savoir si la mémoire est présente ; pour le module esp32 n16r8 selectionnez OPI et la carte ESP32 S3 DEV ; le code indique la présence de la mémoire

<img width="596" height="704" alt="image" src="https://github.com/user-attachments/assets/2437466f-f28f-4f36-b503-6e1806ed74d3" />


[code](https://github.com/arnaudrco/exemples/blob/main/SPI-RAM/SPI-RAM.ino) 

<img width="596" height="704" alt="image" src="https://github.com/user-attachments/assets/65ce9df2-8952-4b75-a97f-946a6673b709" />


<img width="766" height="183" alt="image" src="https://github.com/user-attachments/assets/a4f4a1ae-1769-42b6-b1aa-b6babb44fdc6" />

ESP-ROM:esp32s3-20210327
Build:Mar 27 2021
rst:0x1 (POWERON),boot:0x28 (SPI_FAST_FLASH_BOOT)
SPIWP:0xee
mode:DIO, clock div:1
load:0x3fce2820,len:0x116c
load:0x403c8700,len:0xc2c
load:0x403cb700,len:0x3108
entry 0x403c88b8

    La PSRAM est correctement initialisée

<img width="407" height="97" alt="image" src="https://github.com/user-attachments/assets/44f27aa7-5873-4502-a24c-694c1e812647" />

### correction pour le convertisseur PCM

Certains convertisseurs ne fonctionnent pas du premier coup ; il faut souder les ponts ( cercle rouge ) ; j'ai testé avec la radio par internet avec un ancien esp8266 ou un esp32 

<img width="478" height="149" alt="image" src="https://github.com/user-attachments/assets/c259ec79-9ecb-4ba3-99ea-a2e075b08582" />

## [radio par internet](https://kevinsaye.wordpress.com/2021/03/03/using-an-esp8266-pcm5102a-for-an-mp3-internet-radio/) simple

Le mode d'emploi est en anglais mais cette petite radio sans écran est facile à installer ; avec un esp32 à la place de esp8266 les performances sont correctes

* In Arduino add the ESP8266 Board Manger, discussed here: https://github.com/esp8266/Arduino/blob/master/README.md#using-git-version
* In Arduino, add the library ESP8266Audio
* In Arduino, select the sample code File –> Examples –> ESP8266Audio –> WebRadio
* In Arduino, set the CPU Frequency to 160 MHz Tools –> CPU Frequency
* Set your STASSID and STAPSK in the code
* Upload the code to your ESP then open the serial monitor
* Open your browser to the URL provided in the serial monitor
* In the web browser, type the URL for an MP3 file, such as http://kvbstreams.dyndns.org:8000/wkvi-am as shown below

le son est haché avec ce montage ancien esp8266 très simple ; esp8266 est très pratique pour tester le convertisseur I2S

* RX  Din
* D4  Lrc
* D8  Bck

Sck est relié à la masse

<img width="383" height="483" alt="image" src="https://github.com/user-attachments/assets/f4da8055-e58a-4825-90ea-16a20f01c2a0" />

une page internet

<img width="708" height="382" alt="image" src="https://github.com/user-attachments/assets/e85d70b9-2ebc-400c-8e0e-0c96ca3fd661" />

le son est bien meilleur avec un esp32, les broches 22, 25 et 26 

* GPIO 22 Din
* GPIO 25 Lrc 
* GPIO 26 Bck

<img width="455" height="392" alt="image" src="https://github.com/user-attachments/assets/48f19002-14a6-4e67-a444-cb1a4d0cd050" />

## logiciel

plusieurs environnements sont disponibles ; ma préférence va dans l'orde

* arduino version 2 : malheureusement pour des raisons commerciales il a du mal à reconnaître les cartes "espressif" 

pensez à ajouter les cartes esp ; j'ai pris 
    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
    https://github.com/handledexception/platform-espressif32/blob/esp32-s3-devkitc-1-n16r8v/boards/esp32-s3-devkitc-1-n16r8v.json

* arduino version 1 : attention aux versions des bibliothèques compilation rapide
* IDE espressif :  il faut prendre garde au numéro de version ( 1.44 seule marche pour le projet de drone ) ; idéale pour produits esp 
* PlatformIO : moins intuitive

1. [Développements de code CROUS en micro python](https://github.com/arnaudrco/CROUS-micro-python/wiki)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
* [Math](https://github.com/anumby-source/jouets/wiki/Math)
* [Rust](https://github.com/anumby-source/jouets/wiki/Rust)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
* [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
* [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
* [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
* [ Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [ Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [ Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [ Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [ Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)

1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)