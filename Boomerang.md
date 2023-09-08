8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/exemples/assets/90700891/5f86de23-b9ad-4dc3-b723-a82d7cba6403)


boomerang donnant les informations du vol ?

![image](https://github.com/arnaudrco/exemples/assets/90700891/9bff4f0d-bfa5-4e9c-85d6-72ef99919874)

# version Python

Projet de Gilles D : réaliser un boomerang donnant les informations du vol avec le portage en python de la centrale inertielle reliée à un petit esp 01 en communication I2C

Code disponible [ici](https://github.com/gildeb/Micropython/tree/main/Boomerang)

Projet d'instrumentation du vol d'un boomerang

L'objectif est l'enregistrement de l'accélération est de la vitesse de rotation pendant une durée de 10 secondes (échantillonage à 100Hz).

Les données sont fournies par l'imu MPU6050 piloté par un ESP01 sous micropython, alimenté par une batterie Li-ion (type bouton). Elles sont stockées sur l'ESP01 (fichiers MPU6050_xxx.dat).

Le driver du MPU6050 (module MPU6050dmp20) utilise le DMP (Digital Motion Processing).

L'envoi des commandes à l'ESP01 (démarrage acquisition, récupération/suppression de fichiers) se fait en WiFi (ESP01 en mode Access Point) par socket IP.

    MPU6050_dataServer.py : à lancer au boot de l'ESP01

    MPU6050_dataClient.py : script d'envoi des commandes depuis un PC


# version C/C++

![image](https://github.com/arnaudrco/exemples/assets/90700891/8634bd02-8ecd-48a5-986e-ff119962adba)

# version domotique

Le progiciel de domotique [tasmota-settings](https://tasmota.github.io/docs/MPU-6050/#tasmota-settings) accepte le circuit 

![image](https://github.com/arnaudrco/exemples/assets/90700891/56ad0b1d-36fb-4041-b266-9c44a1959596)


# références

Un bon exemple [mpu6050-esp8266-01-mqtt](https://www.itsalllost.com/mpu6050-esp8266-01-mqtt/)

[Fusée](https://github.com/anumby-source/developpement-voiture/wiki/Fus%C3%A9e)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)