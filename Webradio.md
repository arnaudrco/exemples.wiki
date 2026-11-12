Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

Les enceintes connectées coutent plusieurs centaines d'euros alors que des vieilles enceintes ou des haut-parleurs de PC sont jetés chaque jour : recyclez ! Des anciennes enceintes de PC recyclées en une radio internet ; le caisson de basse est en bas ; installation réussie !

<img width="597" height="593" alt="image" src="https://github.com/user-attachments/assets/2e7820b7-de59-42cf-bca0-bd992cd178ea" />


Que faire d'une vieille enceinte d'ordinateur ? Recyclez la pour en faire une radio internet pour moins de 5€ ! C'est économique en plus !

<img width="519" height="697" alt="image" src="https://github.com/user-attachments/assets/095a6cc0-1f47-455a-b2e0-cf546e93707b" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-HP-auto)

J'ai ajouté un réglage de volume 

<img width="358" height="339" alt="image" src="https://github.com/user-attachments/assets/257dabfc-d412-4118-a488-f8dae23e1830" />

Le réglage se fait avec un "rotary" ou rotacteur circulaire comme la molette dans certains micro-onde  

<img width="897" height="697" alt="image" src="https://github.com/user-attachments/assets/ad8a5c84-ec86-4b48-9bea-04ae6098b626" />

[CODE](https://github.com/arnaudrco/exemples/blob/main/S3-jack/jack-camille-HP-auto/jack-camille-HP-rotary.ino)

## boitier 3D

<img width="628" height="466" alt="image" src="https://github.com/user-attachments/assets/be5e9d21-8efd-4908-b9f1-80e9016c4717" />

merci Pascal pour le magnifique 3D ; les codes des couleurs sont rouge : alimentation , bleu : non connectée ; vert wifi OK

<img width="389" height="500" alt="image" src="https://github.com/user-attachments/assets/5b122f74-d3ee-43c7-bdd4-3b139fa0b4c7" />

boitier ouvert avec connexion wifi établie 

<img width="355" height="307" alt="image" src="https://github.com/user-attachments/assets/e730fc81-ea59-4bd0-8393-e4ced8b41d53" />

fichiers [STL](https://github.com/arnaudrco/exemples/tree/main/jack3/webradioSTL)

<img width="239" height="179" alt="image" src="https://github.com/user-attachments/assets/715dbb22-8e00-44f1-9df2-9a61e13565f4" />


## prototype avec prise audio "jack"

J'ai ajouté le fichier d'initialisation [platformio](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio). Pour avoir un modèle plus solide, je conseille de souder directement "esp" et "jack" ensemble ; fil bleu a ajouter pour avoir la masse ( GND sur esp et broche AGND sur jack ) et c'est tout. La compilation est extrêmement rapide avec PlatformIO. 

<img width="507" height="517" alt="image" src="https://github.com/user-attachments/assets/125ee7ed-44e4-49f4-9122-ed5acf1e9d78" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-auto)

version de Gilles avec volume

<img width="363" height="447" alt="image" src="https://github.com/user-attachments/assets/029d253a-db3f-41c0-aca7-9685d32827f5" />


## prototype avec un s3 "zero"

* I2S_DOUT  sur esp32s3 broche 2
* I2S_BCLK 3
* I2S_LRC  4

version HP

<img width="653" height="674" alt="image" src="https://github.com/user-attachments/assets/6c316902-099f-446e-859f-9a2b2c91b297" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/S3-jack/jack-camille-HP-auto)

# Recevoir la radio par internet

La réception de la bande FM est mauvaise ? Vous voulez une "webradio" qui n’existe pas sur DAB+ ? La réalisation est possible pour quelques euros

[comment-ecouter-radio-france](https://www.radiofrance.fr/comment-ecouter-radio-france). Sur un navigateur web, entrez 

    https://icecast.radiofrance.fr/monpetitfranceinter-midfi.mp3

<img width="659" height="300" alt="image" src="https://github.com/user-attachments/assets/6de56067-c9ba-469d-9c38-2c3ac3713c87" />

Les appareils de type radio K7 n'ont pas toujours de prise audion externe jack . Un petit France Inter peut en cacher un autre ! Version sans prise jack installée dans une ancienne enceinte

<img width="595" height="528" alt="image" src="https://github.com/user-attachments/assets/a3c58532-e124-4731-b8a7-daf3ad9fbf62" />

Vous ne voulez pas d'écran ? un modèle rudimentaire (esp32 sans mémoire ram supplémentaire dans la rubrique en fin de page "comprendre") utilise une adresse internet pour changer la station ou le volume

<img width="504" height="287" alt="image" src="https://github.com/user-attachments/assets/4fa6f810-e1ad-411f-bc69-80f7d7263d26" />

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

### correction pour le convertisseur PCM

Certains convertisseurs ne fonctionnent pas du premier coup ; il faut souder les ponts ( cercle rouge ) ; j'ai testé avec la radio par internet avec un ancien esp8266 ou un esp32 

<img width="478" height="149" alt="image" src="https://github.com/user-attachments/assets/c259ec79-9ecb-4ba3-99ea-a2e075b08582" />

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

# Liens

* [Webradio-avec-affichage](https://github.com/arnaudrco/exemples/wiki/Webradio-avec-affichage)
* [Webradio-esp8266](https://github.com/anumby-source/jouets/wiki/Webradio-esp8266)
* [recyclage](https://github.com/arnaudrco/exemples/wiki/Recyclage)
* [Recyclage-piles](https://github.com/arnaudrco/exemples/wiki/Recyclage-piles)
* [PlatformIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio)
* [Développements CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
* [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
* [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)

[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)