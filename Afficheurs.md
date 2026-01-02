8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

les afficheurs ne sont pas toujours fiables ; un module arduino ou esp avec un programme de test est bien pratique ; lorsque c'est possible, un montage sans soudure sur une plaque : je branche et je teste aussitôt sur des "bancs de test" : un montage simple avec un programme en [Python](https://github.com/arnaudrco/CROUS-micro-python/wiki#affichage-sur-%C3%A9cran-oled-pour-esp32) ou des exemples déjà préparés en C :

# [Les différents afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
# [Afficheur-LVGL](https://github.com/anumby-source/developpement-voiture/wiki/Afficheur-LVGL)
# [Afficheurs-autonomes](https://github.com/anumby-source/developpement-voiture/wiki/Afficheurs-autonomes)
# [Afficheur papier électronique](https://github.com/arnaudrco/exemples/wiki/Afficheur-papier-%C3%A9lectronique)

## affichage météo 

Voulez vous avoir l'information météo des aeroports ? l'affichage est intégré à un esp32S3 

<img width="652" height="529" alt="image" src="https://github.com/user-attachments/assets/479dadb4-b3f2-4a2b-b0e8-85b71629cf24" />


Montage d'un écran S3-1732s019 avec platformio

<img width="1068" height="552" alt="image" src="https://github.com/user-attachments/assets/03ab08aa-b750-4fcc-b26e-0d54add7b4b9" />


Tuto https://github.com/OttoMeister/ESP32-1732S019/blob/main/ESP32-1732S019_Display1.ino

    git clone https://github.com/OttoMeister/ESP32-1732S019
    cd ESP32-1732S019/
    platformio run 
    platformio run --upload-port  /dev/ttyUSB0 -t upload
    platformio run --monitor-port /dev/ttyUSB0 -t monitor

Pour avoir la météo locale, mettre à jour le code de l'aeroport le plus proche ( LFPO pour Orly par exemple )
 
    const char* metar = "https://aviationweather.gov/api/data/metar?ids=LFPO&format=json";// LFPO = Orly (France)

code [ICI](https://github.com/arnaudrco/exemples/blob/main/ESP32-1732S019-main/ESP32-1732S019_Display1.ino)
