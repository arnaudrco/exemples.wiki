8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

les afficheurs ne sont pas toujours fiables ; un module arduino ou esp avec un programme de test est bien pratique ; lorsque c'est possible, un montage sans soudure sur une plaque : je branche et je teste aussitôt sur des "bancs de test" : un montage simple avec un programme en [Python](https://github.com/arnaudrco/CROUS-micro-python/wiki#affichage-sur-%C3%A9cran-oled-pour-esp32) ou des exemples déjà préparés en C :

# Prévision météo

Comment réparer une station météo en panne à cause du [fabricant](https://github.com/arnaudrco/visio/wiki/Changer-les-usages#ne-jetez-pas-votre-station-m%C3%A9t%C3%A9o) ? 

## recevoir le signal 

Pour comprendre le fonctionnement, l'utilitaire  "rtl_433" est particulièrment efficace ; il fonctionne sur 433 MHz mais aussi 868 MHz 

    sudo rtl_433 -R 32 -f 868300000

<img width="871" height="574" alt="image" src="https://github.com/user-attachments/assets/fe247995-921e-44be-8ced-1ca4190a84ad" />

https://github.com/merbanan/rtl_433

## capteur météo

<img width="389" height="429" alt="image" src="https://github.com/user-attachments/assets/622866dc-c4ef-47d5-9bcf-c571eebd874b" />


## Communication

<img width="803" height="341" alt="image" src="https://github.com/user-attachments/assets/4ed28fd6-150a-4983-8bdb-693b7ddc06db" />

Le protocole de communication TX29 

http://fredboboss.free.fr/articles/tx29.php/

Calcul CRC

   CRC-8 = 0x31 / x8 + x5 + x4 + 1


    #define CRC_POLY 0x31
    uint8_t crc = 0; /* global variable, holds the CRC */
    void compute_crc(uint8_t b) {
       uint8_t do_xor;
       uint8_t reg;
    reg = crc;
    do_xor = (reg & 0x80);
    reg <<=1;
    reg |= b;
    if (do_xor)
    {
        reg ^= CRC_POLY;
    }
    crc = reg;}




## la station

<img width="346" height="260" alt="image" src="https://github.com/user-attachments/assets/73d9d11b-ea9f-4508-ae00-0d7cbd4d4480" />

https://www.linux-magazine.com/Online/Features/Reading-Weather-Data-with-Software-Defined-Radio

# affichage météo simple

Comment creer un écran d'affichage ? j'utilise l'information météo des aéroports

sur un écran 320x240 intégré avec esp32

<img width="310" height="169" alt="image" src="https://github.com/user-attachments/assets/733f1a71-3787-4796-b5d5-82b11abfc248" />

https://github.com/arnaudrco/exemples/tree/main/ESP32-2432S028R-main

sur un écran 320x170

<img width="592" height="446" alt="image" src="https://github.com/user-attachments/assets/260685e7-fcd1-4aa0-b615-77dc2050124f" />

l'affichage est intégré à un esp32S3 

<img width="652" height="529" alt="image" src="https://github.com/user-attachments/assets/479dadb4-b3f2-4a2b-b0e8-85b71629cf24" />

## [installation avec platformio](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio#m%C3%A9t%C3%A9o-des-a%C3%A9roports)

## comprendre la météo

Comment avoir une météo fiable ? Regarder  METAR ! Observations et prévisions météorologiques de plus de 4000 aéroports (messages METAR et TAF). Les stations disponibles sont représentées par des disques jaunes

https://fr.allmetsat.com/metar-taf/france.php?icao=LFPN

<img width="452" height="596" alt="image" src="https://github.com/user-attachments/assets/6ac22fd0-3911-49ec-82fb-b5a8728beba2" />


    Response received:    [{"icaoId":"LFPO","receiptTime":"2026-01-02T19:02:25.907Z","obsTime":1767380400,"reportTime":"2026-01-02T19:00:00.000Z","temp":1,"dewp":-1,"wdir":280,"wspd":5,"visib":"6+","altim":1009,"qcField":2,"metarType":"METAR","rawOb":"METAR LFPO 021900Z AUTO 28005KT CAVOK 01/M01 Q1009","lat":48.717,"lon":2.384,"elev":88,"name":"Paris/Orly Fld, ID, FR","cover":"CAVOK","clouds":[],"fltCat":"VFR"}] Temperature: 1 

<img width="346" height="424" alt="image" src="https://github.com/user-attachments/assets/0647bf06-d12b-405c-a047-cba50002bf16" />

# station météo simple

Le vieux projet ne semble plus disponible sur le site du créateur ; heureusement j'avais gardé les sources ; un peu de carton, un montage rustique sur une plaque d'époxy et quelques composants courants suffisent

<img width="391" height="545" alt="image" src="https://github.com/user-attachments/assets/3c066328-d33b-49ef-98b2-9c9c5bc4c01e" />

Le projet est ancien ; les composants sont réduits à un esp8266 et un écran ; l'afficheur doit être relié sur esp en mode SPI 

<img width="818" height="441" alt="image" src="https://github.com/user-attachments/assets/c1ae52f3-e5d1-4e21-82c6-a38468d2f01e" />

[PDF](https://github.com/anumby-source/jouets/tree/main/clique-et-connect/esp8266-weather-station-StEtienne) 

écran d'accueil en attendant la connexion WIFI

<img width="620" height="678" alt="image" src="https://github.com/user-attachments/assets/88d1634c-da53-4037-800d-657f1c34674b" />

## initialisation 

la partie logicielle est complexe ; il faut récupérer une clé (API) sur openweathermap ; la clé est à mettre dans le fichier "settings"

// OpenWeatherMap Settings
// Sign up here to get an API key: https://docs.thingpulse.com/how-tos/openweathermap-key/
String OPEN_WEATHER_MAP_APP_ID = "xxxxxxxxxxxxxxxxxxxxxxxxxxxx" ; // <<<< A METTRE A JOUR 

<img width="671" height="452" alt="image" src="https://github.com/user-attachments/assets/714fa08e-6f6c-4a0e-9eb3-a68d1b8dc39a" />



1. [Jouets](https://github.com/anumby-source/jouets/wiki)
1. [Webradio](https://github.com/arnaudrco/exemples/wiki/Webradio)
1. [Webcaméra](https://github.com/arnaudrco/exemples/wiki/Webcam%C3%A9ra)
1. [Station météo](https://github.com/arnaudrco/exemples/wiki/Afficheur-meteo)
1. [Jouets à construire pour tout petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
1. [télécommande IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Boîtes à musique](https://github.com/arnaudrco/exemples/wiki/Bo%C3%AEtes-%C3%A0-musique)
1. [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
1. [Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)





