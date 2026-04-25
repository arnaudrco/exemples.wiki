8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

comprendre comment construire son firmware et utiliser un firmware pré compilé

# [Webcaméra](https://github.com/arnaudrco/exemples/wiki/Webcam%C3%A9ra)

j'utilise une version commerciale toute faite qui a directement une fonction caméra

# firmware pré compilé avec micropython

## solution 1

en prenant le firmware "freenove"

<img width="409" height="169" alt="image" src="https://github.com/user-attachments/assets/c8bcf775-d73b-4645-a86a-d8ab520d6e01" />

https://github.com/cnadler86/micropython-camera-API/releases

## solution 2

<img width="367" height="503" alt="image" src="https://github.com/user-attachments/assets/409f1105-3daa-45d4-b028-88c72e351305" />

pas facile de faire son propre "micropython" 

    Download MicroPython firmware file firmware.bin
    Download script files help.py, html.py, site.py, webcam.py, and wifi.py
    Flash the firmware.bin to your ESP32-Camera board
    Save the five script files onto the flash file system of your ESP32-Camera board.
    Install thonny Python IDE from https://thonny.org/

celui ci est prêt https://github.com/shariltumin/esp32-cam-micropython-2022/tree/main

# Compiler son propre firmware micropython 

Comment avoir son propre "firmware" ? ce n'est pas toujours simple pour avoir son propre micropython ; je peux créer moi même mes propres extensions avec l'environnement de développement esp "ESP-IDF"

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32S3/main.py)

je n'ai pas trouvé de version python avec une fonction camera() compilable ; je prépare un compilateur pour esp 

    git clone --recursive https://github.com/espressif/esp-idf.git
    cd esp-idf
    ./install.sh
    . ./export.sh

l'environnement change souvent ; 4.4.6 est une version ancienne stable 

    cd ~/esp-idf
    git checkout v4.4.6
    ./install.sh
    . ./export.sh

La compilation ne marche pas toujours ; les modules git de ESP-IDF peuvent être incomplets ; je force le téléchargement des sous-modules manquants.

    cd ~/esp-idf
    git submodule deinit -f .
    git submodule update --init --recursive
    ./install.sh

j'installe ensuite micropython

    git clone https://github.com/micropython/micropython.git
    cd micropython

Activez la camera dans ports/esp32/boards/ESP32_GENERIC_S3/xxxx.cmake en ajoutant set(MICROPY_PY_ESP32_CAMERA 1)

<img width="657" height="247" alt="image" src="https://github.com/user-attachments/assets/6e9273f6-54cc-44b3-ad04-c164bf51fa00" />

compiler 

    cd micropython/ports/esp32
    make BOARD=ESP32_GENERIC_S3

# serveur WIFI avec caméra "esp"

Pour flasher un firmware MicroPython `esp32spiram` sur ESP32-S3 direct depuis le navigateur, j'utilise WebSerial. 

    https://espressif.github.io/esptool-js/

<img width="780" height="409" alt="image" src="https://github.com/user-attachments/assets/adbee9aa-f7e4-44b8-acb0-8c81b486f941" />


# références 

* [répéteur](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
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

1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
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
