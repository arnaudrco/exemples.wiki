8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Des anciennes enceintes de PC recyclées en une radio internet ; le caisson de basse est en bas ; installation réussie !

<img width="597" height="593" alt="image" src="https://github.com/user-attachments/assets/2e7820b7-de59-42cf-bca0-bd992cd178ea" />


Que faire d'une vieille enceinte d'ordinateur ? Recyclez la pour en faire une radio internet pour moins de 5€ ! C'est économique en plus !

<img width="519" height="697" alt="image" src="https://github.com/user-attachments/assets/095a6cc0-1f47-455a-b2e0-cf546e93707b" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-HP-auto)

Il existe de nombreux tutos sur internet pour réaliser une radio internet ; que faire si cela ne marche pas ou si je n'ai pas exactement les bons composants, ou que l'un des composants soit défectueux ? J'ai ajouté une rubrique "comprendre" en fin de page bien pratique 

https://github.com/user-attachments/assets/945c3bb9-92b5-4fbe-8e1d-ea5ba34b064a

## prototype avec un s3 "super mini"

J'ai ajouté le fichier d'initialisation [platformio](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio). Pour avoir un modèle plus solide, je conseille de souder directement "esp" et "jack" ensemble ; fil bleu a ajouter pour avoir la masse ( GND sur esp et broche AGND sur jack ) et c'est tout. La compilation est extrêmement rapide avec PlatformIO. 

<img width="507" height="517" alt="image" src="https://github.com/user-attachments/assets/125ee7ed-44e4-49f4-9122-ed5acf1e9d78" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-auto)

# Recevoir la radio par internet

La réception de la bande FM est mauvaise ? Vous voulez une "webradio" qui n’existe pas sur DAB+ ? La réalisation est possible pour quelques euros

[comment-ecouter-radio-france](https://www.radiofrance.fr/comment-ecouter-radio-france). Sur un navigateur web, entrez 

    https://icecast.radiofrance.fr/monpetitfranceinter-midfi.mp3

<img width="659" height="300" alt="image" src="https://github.com/user-attachments/assets/6de56067-c9ba-469d-9c38-2c3ac3713c87" />

Les appareils de type radio K7 n'ont pas toujours de prise audion externe jack . Un petit France Inter peut en cacher un autre ! Version sans prise jack installée dans une ancienne enceinte

<img width="595" height="528" alt="image" src="https://github.com/user-attachments/assets/a3c58532-e124-4731-b8a7-daf3ad9fbf62" />

Vous ne voulez pas d'écran ? un modèle rudimentaire (esp32 sans mémoire ram supplémentaire dans la rubrique en fin de page "comprendre") utilise une adresse internet pour changer la station ou le volume

<img width="504" height="287" alt="image" src="https://github.com/user-attachments/assets/4fa6f810-e1ad-411f-bc69-80f7d7263d26" />

## construction 

<img width="803" height="503" alt="image" src="https://github.com/user-attachments/assets/563072d1-b113-4df3-915e-7a012ba56169" />

Télécharger avant audioI2S le [zip](https://github.com/schreibfaul1/ESP32-audioI2S) avant ; code [testé](https://github.com/arnaudrco/CROUS-micro-python/blob/main/jack.h)

<img width="594" height="360" alt="image" src="https://github.com/user-attachments/assets/dfe13865-6c5a-4aff-8496-ab67b1e28831" />


## logiciel

<img width="670" height="517" alt="image" src="https://github.com/user-attachments/assets/73171380-597b-42af-b751-1974e4cf4b02" />

MAX98357A (sortie haut parleur 3W) ou PCM5102a (sortie jack)

<img width="354" height="216" alt="image" src="https://github.com/user-attachments/assets/396b09ae-e90e-4480-ba76-0d340b9fba5f" />

# Comprendre le montage

Le tuto le plus détaillé est en chinois ! Lire [macsbug](https://macsbug.wordpress.com/2022/08/20/web-radio-esp32-2432s028-i2s/) ; j'ai ajouté des explications pour le cablage

Pas facile d'utiliser la sortie série I2S ! Il faut absolument tester cette bibliothèque : elle est géniale et avec un [wiki](https://github.com/schreibfaul1/ESP32-audioI2S/wiki)

https://github.com/schreibfaul1/ESP32-audioI2S

<img width="676" height="107" alt="image" src="https://github.com/user-attachments/assets/10f447ec-ab11-46eb-8fff-f4f9506d7a64" />

https://github.com/arnaudrco/exemples/blob/main/WebRadio_ESP32_2432S028R_P.zip



<img width="493" height="317" alt="image" src="https://github.com/user-attachments/assets/657ab3cf-1375-4c01-a3fb-20fef5d4b56a" />

## montage de l'interface jack ou HP

<img width="460" height="270" alt="image" src="https://github.com/user-attachments/assets/f9488290-c2d2-4169-bfdc-c1dd36e5aee7" />

## câblage  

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
PASSWORD = "xxx"     # Enter your WiFi password

### auto connexion

Je n'ai pas les mots de passe ? Augustin veut un appareil ; il existe une bibliothèque magique "WiFiManager" pour réaliser une auto connexion

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-HP-auto)

<img width="588" height="452" alt="image" src="https://github.com/user-attachments/assets/1212a1da-9bc3-442a-a61f-c8cf5d7e6503" />

et voila, le papa d'Augustin peut rentrer le mot de passe de sa box

<img width="479" height="312" alt="image" src="https://github.com/user-attachments/assets/843b0e38-8c2c-43bb-830c-b946a0d86610" />

# Comprendre le fonctionnement

que faire si cela ne marche pas ? Comment fonctionne chacun des éléments ? 

## [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs)

J'ai préparé une rubrique [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs) avec un module arduino ou esp et des programmes de test bien pratiques ; lorsque c'est possible, un montage sans soudure sur une plaque : je branche et je teste aussitôt sur des "bancs de test"

## [montage](https://github.com/anumby-source/jouets/wiki/Montages)

Le montage est difficile : il remplace les anciens montages avec un "gros" rasberry ; suppose d'avoir suffisamment de mémoire et un convertisseur ; très économique. Je propose de tester d'abord le convertisseur (I2S) en fin de page ; avec l'ajout d'une mémoire rapide ([PSRAM](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)), le son est "stocké" et la restitution plus fluide 

### RAM "[psram](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)" 

Pas facile ; on peut ajouter de la mémoire sur l'écran

<img width="510" height="459" alt="image" src="https://github.com/user-attachments/assets/53f40dc7-3145-4f75-a665-c6ea5a5f29d8" />

    clock (GPIO17)
    chip select (GPIO16)

Lire le montage RAM et prise JACK https://github.com/hexeguitar/ESP32_TFT_PIO/blob/main/README.md

<img width="684" height="473" alt="image" src="https://github.com/user-attachments/assets/91f33d50-386d-43df-b711-66b5d8af86d8" />


Pas facile de savoir si la mémoire (  pseudo statique RAM ) est présente ; pour le module esp32 n16r8 sélectionnez OPI et la carte ESP32 S3 DEV ; le code indique la présence de la mémoire

<img width="596" height="704" alt="image" src="https://github.com/user-attachments/assets/957ddc22-787e-44e6-a2b5-d01a8194f17f" />

[code perso de test ICI](https://github.com/arnaudrco/exemples/blob/main/SPI-RAM/SPI-RAM.ino) 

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

[code WebRadio](https://github.com/arnaudrco/exemples/tree/main/WebRadio)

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

en changeant l'adresse

<img width="573" height="271" alt="image" src="https://github.com/user-attachments/assets/ad1f07b6-2d06-41a3-87f7-b19e71445d6c" />

le son est bien meilleur avec un esp32, les broches 22, 25 et 26 

* GPIO 22 Din
* GPIO 25 Lrc 
* GPIO 26 Bck

<img width="455" height="392" alt="image" src="https://github.com/user-attachments/assets/48f19002-14a6-4e67-a444-cb1a4d0cd050" />

## logiciel

plusieurs environnements sont disponibles ; ma préférence va dans l'orde

* [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino) version 2 : malheureusement pour des raisons commerciales il a du mal à reconnaître les cartes "espressif" 

pensez à ajouter les cartes esp ; j'ai pris 

      https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
      https://github.com/handledexception/platform-espressif32/blob/esp32-s3-devkitc-1-n16r8v/boards/esp32-s3-devkitc-1-n16r8v.json
      https://espressif.github.io/arduino-esp32/package_esp32_index.json
      http://arduino.esp8266.com/stable/package_esp8266com_index.json

* [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino) version 1 : attention aux versions des bibliothèques compilation rapide
* IDE espressif :  il faut prendre garde au numéro de version ( 1.44 seule marche pour le projet de drone ) ; idéale pour produits esp 
* [PlatformIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio) : moins intuitive, le type de carte doit être ecrit explicitement dans un fichier PlatformIO.ini 

<img width="1074" height="802" alt="image" src="https://github.com/user-attachments/assets/f5416f36-7411-46de-a6c1-92f9f846c158" />

voir [Afficheur-meteo](https://github.com/arnaudrco/exemples/wiki/Afficheur-meteo) un exemple de programme

## visalisation I2S par oscilloscope

Le bus I2S a un [fonctionnement](file:///home/nano/T%C3%A9l%C3%A9chargements/an5086-i2s-protocol-emulation-on-stm32l0-series-microcontrollers-using-a-standard-spi-peripheral-stmicroelectronics.pdf)  

<img width="515" height="153" alt="image" src="https://github.com/user-attachments/assets/43b8b76b-4cb5-4669-835d-0c53b60a0b7e" />

Pour notre application I2S audio rythmé par une horloge (signal "clock" SCK de synchronisation )  pour transmettre des mots ( WS) composé de bits ( most significant bit MSB ou least significant LSB ) 

<img width="1075" height="293" alt="image" src="https://github.com/user-attachments/assets/97e53814-d6db-4c6b-8476-04c0d4b5aad3" />

Tout le monde n'a pas d'analyseur numérique à 3 voies ; avec un oscilloscope plus simple à 2 entrées, je visualise Lrc (courbe jaune) et Din (bleu)

<img width="438" height="467" alt="image" src="https://github.com/user-attachments/assets/5d9f710c-9291-4272-9814-882dfb9d5999" />

De même avec Lrc (courbe jaune) et Bck (bleu)

<img width="435" height="467" alt="image" src="https://github.com/user-attachments/assets/603ec99e-6267-454e-a7e4-4db0a16dc442" />

Comment reconnaitre les sorties avec la fréquence ? le signal "Bck" est celui à la fréquence le plus élevée (700 KHz à 1.5 MHz), le signal "Din" la plus basse (20 KHz )

## radio simple 

J'ai pris un module [esp32S2](https://github.com/arnaudrco/CROUS-micro-python/wiki/esp32-S2-ou-S3) avec de la mémoire PSRAM

https://github.com/arnaudrco/exemples/tree/main/jack3

https://github.com/arnaudrco/CROUS-micro-python/wiki/esp32-S2-ou-S3


## changer de station

Le code doit être modifié ; la commande est "connecttohost" avec l'adresse URL ; pour mettre FIP pour avoir du jazz :

  audio.connecttohost("http://icecast.radiofrance.fr/fipjazz-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/fipworld-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/fip-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/franceinfo-midfi.mp3");
  //audio.connecttohost("http://tsfjazz.ice.infomaniak.ch/tsfjazz-high.mp3");


Lite d'adresse URL

Stations France Inter, Mon Petit France Inter, franceinfo...

    https://stream.radiofrance.fr/franceinter/franceinter.m3u8
    https://stream.radiofrance.fr/franceinterlamusiqueinter/franceinterlamusiqueinter.m3u8?
    https://stream.radiofrance.fr/monpetitfranceinter/monpetitfranceinter.m3u8
    https://stream.radiofrance.fr/franceinfo/franceinfo.m3u8?
    https://stream.radiofrance.fr/franceculture/franceculture.m3u8?
    https://stream.radiofrance.fr/fbchansonfrancaise/fbchansonfrancaise.m3u8?

### choix du débit

Lire https://fluxradios.blogspot.com/2014/07/flux-url-france-inter.html

<img width="613" height="460" alt="image" src="https://github.com/user-attachments/assets/59ecb4e5-3aab-4af7-b10c-6a546f13b54f" />

## posez des questions

pas facile de comprendre les applications "API" ; j'envoie une question (requete) et le site me répond ; c'est très bien expliqué pour radiofrance 


Les stations de radio sont "rangées" par marque. Il est possible de récupérer l'ensemble de ces marques avec la requête suivante :

{
  brands {
    id
    title
    baseline
    description
    websiteUrl
    playerUrl
    liveStream
  }
}

pour les curieux https://developers.radiofrance.fr/doc

radiofrance donne même un tuto https://developers.radiofrance.fr/doc/tutorial-by-example/list-brands

pour les curieux, je fais pareil pour la météo 

https://github.com/arnaudrco/exemples/wiki/Afficheur-meteo

# Autres pages

1. [PlatformIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio)
1. [Développements de code CROUS en micro python](https://github.com/arnaudrco/CROUS-micro-python/wiki)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)

[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)