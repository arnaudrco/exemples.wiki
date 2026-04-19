8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

avoir une caméra embarquée ? j'avais réalisé des montages esp-cam ; essai avec un esp32s3 

    git clone https://github.com/micropython/micropython.git
    cd micropython

# serveur WIFI avec caméra "esp"

Pour flasher un firmware MicroPython `esp32spiram` sur ESP32-S3 direct depuis le navigateur, j'utilise WebSerial. 

    https://espressif.github.io/esptool-js/

<img width="780" height="409" alt="image" src="https://github.com/user-attachments/assets/adbee9aa-f7e4-44b8-acb0-8c81b486f941" />


# serveur WIFI avec caméra "freenove"

Le serveur WIFI avec caméra installée sur un esp32s3 ; Image prise avec la caméra (OV2640) 

<img width="644" height="620" alt="image" src="https://github.com/user-attachments/assets/07fab3d1-30a2-4a97-8ce8-db4fa39cdba4" />

montage sans soudure

<img width="846" height="380" alt="image" src="https://github.com/user-attachments/assets/7eeaa492-e6cf-4705-b4a5-02f26d603e88" />


[mode d'emploi constructeur freenove](https://docs.freenove.com/projects/fnk0060/en/latest/fnk0060/codes/Python/30_Camera_Web_Server.html)

<img width="745" height="458" alt="image" src="https://github.com/user-attachments/assets/7a1391de-e009-4a15-9828-604eb1aad0ba" />

## installation micropython

le seul logiciel qui marche est celui du constructeur !

<img width="631" height="429" alt="image" src="https://github.com/user-attachments/assets/7240f5be-82cc-45be-8495-132cbeeeac63" />

il existe des montages très simples

<img width="259" height="194" alt="image" src="https://github.com/user-attachments/assets/976435f6-f552-434b-9052-46800280ec32" />

### installation camera et afficheur st7789

<img width="557" height="845" alt="image" src="https://github.com/user-attachments/assets/8c963305-162e-40c1-80ac-d40b9941e18b" />

JPEG -- 4
  YUV422 -- 1
  GRAYSCALE -- 3
  RGB565 -- 0
  FRAME_96X96 -- 0
  FRAME_QQVGA -- 1
  FRAME_QCIF -- 2
  FRAME_HQVGA -- 3
  FRAME_240X240 -- 4
  FRAME_QVGA -- 5
  FRAME_CIF -- 6
  FRAME_HVGA -- 7
  FRAME_VGA -- 8
  FRAME_SVGA -- 9
  FRAME_XGA -- 10
  FRAME_HD -- 11
  FRAME_SXGA -- 12
  FRAME_UXGA -- 13
  FRAME_FHD -- 14
  FRAME_P_HD -- 15
  FRAME_P_3MP -- 16
  FRAME_QXGA -- 17
  FRAME_QHD -- 18
  FRAME_WQXGA -- 19
  FRAME_P_FHD -- 20
  FRAME_QSXGA -- 21
  FRAME_QSXGA -- 21
  WB_NONE -- 0
  WB_SUNNY -- 1
  WB_CLOUDY -- 2
  WB_OFFICE -- 3
  WB_HOME -- 4
  EFFECT_NONE -- 0
  EFFECT_NEG -- 1
  EFFECT_BW -- 2
  EFFECT_RED -- 3
  EFFECT_GREEN -- 4
  EFFECT_BLUE -- 5
  EFFECT_RETRO -- 6
  XCLK_10MHz -- 10000000
  XCLK_20MHz -- 20000000
  DRAM -- 1
  PSRAM -- 0

un module 7789 est installé

<img width="408" height="121" alt="image" src="https://github.com/user-attachments/assets/4c287267-34e7-47b6-8119-c57e18071590" />


[CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/esp32S3/Python_Codes/15.1_Camera_WebServer) 

# [caméra thermique](https://github.com/arnaudrco/exemples/wiki/Camera-thermique)

https://www.makerfabs.com/blog/post/diy-a-thermal-imaging-monitor

certains esp ont aussi un écran intégré

<img width="431" height="305" alt="image" src="https://github.com/user-attachments/assets/e57e02ee-4e5d-4826-96fb-dcedadae1dc0" />

en montant une camera IR [MLX90640](https://www.makerfabs.com/mabee-mlx90640.html)

<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/8f34b495-a481-4fd8-8fca-4365aaa306b1" />

# robot avec webcamera

Nous animons des séances pour utiliser l'intelligence articielle avec des enfants ; certains projets sont très simples et la construction est amusante ; merci Gilles pour tes robots qui se conduisent du doigt a lire sur https://github.com/gildeb/FPV-car


Les modules esp32-cam sont "anciens"

<img width="131" height="160" alt="image" src="https://github.com/user-attachments/assets/0d166268-d122-41bb-b3f5-405684b60d9f" />

Avec un robot à assembler 

<img width="547" height="379" alt="image" src="https://github.com/user-attachments/assets/18346e27-8c7b-4289-873b-61643159923e" />

le robot a construire

<img width="410" height="281" alt="image" src="https://github.com/user-attachments/assets/b7b572c2-ed07-4a7f-b660-4ce114bd5e2a" />

## essais

Thonny se connecte sur le réseau de la maison

<img width="880" height="781" alt="image" src="https://github.com/user-attachments/assets/fc7f2d6e-13ed-4cf4-8ed9-37801a099e12" />

Le micropython standard ne marche pas ; le logiciel est mis à jour avec Thonny ; il a la bibliothèque "camera"

<img width="638" height="441" alt="image" src="https://github.com/user-attachments/assets/2e66f822-8f01-4d7d-a0c5-c3c19d54db5a" />

pour charger python, la touche GPIO 0 doit être mise à 0 à la mise en tension (mode boot)

<img width="326" height="159" alt="image" src="https://github.com/user-attachments/assets/00030493-0900-4835-9ef4-b0861ca47774" />

joystick virtuel sur le smartphone

<img width="392" height="455" alt="image" src="https://github.com/user-attachments/assets/abbd1a97-3670-4059-b427-6f6ed438030a" />

# comprendre le logiciel

<img width="313" height="407" alt="image" src="https://github.com/user-attachments/assets/01745881-cffd-45b9-a2ee-5e64d0db9623" />


le micropython standard n'a pas de fonction "camera" ; il existe heureusement un excellent dépot "lemariva"

https://github.com/lemariva/micropython-camera-driver

<img width="466" height="85" alt="image" src="https://github.com/user-attachments/assets/96990f05-19f4-4b4c-97ff-12de73cafba4" />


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