8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# [Webcaméra](https://github.com/arnaudrco/exemples/wiki/Webcam%C3%A9ra)

j'utilise une version commerciale toute faite qui a directement une fonction caméra

# Compiler une version avec caméra

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32S3/main.py)

je n'ai pas trouvé de version python avec une fonction camera() compilable ; je prépare un compilateur pour esp 

    git clone --recursive https://github.com/espressif/esp-idf.git
    cd esp-idf
    ./install.sh
    . ./export.sh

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
