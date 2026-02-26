8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# Création d'un point d'accès

Gateway installé à Orsay

<img width="638" height="441" alt="image" src="https://github.com/user-attachments/assets/da90ab60-4d8a-488d-965a-60fcbb6adeef" />

## firmware

<img width="1224" height="635" alt="image" src="https://github.com/user-attachments/assets/32d292f7-7a65-4624-bf16-91537169ccfe" />

esp32    //\ E S H T /\ S T / C

[0m[32mINFO  [0m| ??:??:?? 0 [32mBooted, wake cause 0 (boot count 1), reset_reason=reset
[0m[34mDEBUG [0m| ??:??:?? 0 [34mFilesystem files (24576/1048576 Bytes):
[0m[34mDEBUG [0m| ??:??:?? 0 [34m /prefs/channels.proto (57 Bytes)
[0m[34mDEBUG [0m| ??:??:?? 0 [34m /prefs/device.proto (64 Bytes)
[0m[34mDEBUG [0m| ??:??:?? 0 [34m /prefs/nodes.proto (245 Bytes)
[0m[34mDEBUG [0m| ??:??:?? 0 [34m /static/.gitkeep (0 Bytes)
[0m[   103][I][esp32-hal-i2c.c:75] i2cInit(): Initialising I2C Master: sda=21 scl=22 freq=100000
[34mDEBUG [0m| ??:??:?? 0 [34mPower::lipoInit lipo sensor is not ready yet
[0m[34mDEBUG [0m| ??:??:?? 0 [34mUse analog input 35 for battery level
[0m[32mINFO  [0m| ??:??:?? 0 [32mADC config based on reference voltage stored in eFuse
[0m[32mINFO  [0m| ??:??:?? 0 [32mScan for i2c devices
[0m[34mDEBUG [0m| ??:??:?? 0 [34mScan for I2C devices on port 1
[0m[32mINFO  [0m| ??:??:?? 0 [32mNo I2C devices found
[0m[34mDEBUG [0m| ??:??:?? 0 [34macc_info = 0
[0m[32mINFO  [0m| ??:??:?? 0 [32mS:B:3,2.7.15.567b8ea,tlora-v2-1-1_6,meshtastic/firmware
[0m[32mINFO  [0m| ??:??:?? 0 [32mBuild timestamp: 1763424000
[0m[34mDEBUG [0m| ??:??:?? 0 [34mTotal heap: 171424
[0m[34mDEBUG [0m| ??:??:?? 0 [34mFree heap: 132956
[0m[34mDEBUG [0m| ??:??:?? 0 [34mTotal PSRAM: 0
[0m[34mDEBUG [0m| ??:??:?? 0 [34mFree PSRAM: 0
[0m[34mDEBUG [0m| ??:??:?? 0 [34mNVS: UsedEntries 88, FreeEntries 542, AllEntries 630, NameSpaces 4
[0m[34mDEBUG [0m| ??:??:?? 0 [34mSetup Preferences in Flash Storage
[0m[34mDEBUG [0m| ??:??:?? 0 [34mNumber of Device Reboots: 12
[0m[32mINFO  [0m| ??:??:?? 0 [32mBLE OTA firmware version 0.3.0.c535519
[0m[32mINFO  [0m| ??:??:?? 0 [32mNo WiFi OTA firmware available
[0m[32mINFO  [0m| ??:??:?? 0 [32mInit NodeDB

## test de connexion

<img width="474" height="428" alt="image" src="https://github.com/user-attachments/assets/f5b17c4c-90ce-49c4-b2e2-bf1b8fb48ce6" />

Avec le navigateur Brave je branche sur USB mon module

    https://client.meshtastic.org/nodes

# Une invention française

<img width="300" height="82" alt="image" src="https://github.com/user-attachments/assets/02a5c465-bb0c-4d24-a4b0-7821d0bd515c" />

LoRa (Long Range) : En 2009, deux ingénieurs français développent à Grenoble le transport des données sur une très longue distance en consommant un minimum d’énergie avec une technique de modulation à étalement de spectre ordinairement utilisée pour les sonars maritimes. 


# LORA programmé en python

## avec un pico

<img width="399" height="560" alt="image" src="https://github.com/user-attachments/assets/68a2ef64-c237-45b5-8669-5568caec18f3" />

code [ICI](https://github.com/arnaudrco/exemples/blob/main/lora.py)

<img width="636" height="243" alt="image" src="https://github.com/user-attachments/assets/95f66c7b-80b6-47d6-bfc1-cd058cb00158" />

### branchement LLCC68

<img width="721" height="322" alt="image" src="https://github.com/user-attachments/assets/879380b8-4c28-4bd2-a9ab-e54dff3e0bc7" />


https://domoticx.net/docs/lora-communication-advanced/

## avec un esp

<img width="743" height="510" alt="image" src="https://github.com/user-attachments/assets/f1180e82-3994-4e0d-9cb8-57dba62aed66" />

https://github.com/xreef/EByte_LoRa_E220_micropython_library



# carte du réseau

<img width="237" height="209" alt="image" src="https://github.com/user-attachments/assets/360b4d99-c5ff-4f6c-84bb-b0d398561dde" />

https://wiki.mesh-idf.fr/fr/Carte/Carte

Message de Fred : des appareils qui utilisent Lora pour créer un réseau meshtastic. C'est plutôt pas mal car en achetant un simple modem à 20 € qui se branche sur le téléphone ou un device complet pour 30 € (cardputer adv) à 70 € (lilygo t deck), on peut échanger des messages individuellement ou en groupe, sans avoir aucun abonnement ni opérateur ! On recrute donc comme un opérateur mais gratuit et libre

<img width="219" height="253" alt="image" src="https://github.com/user-attachments/assets/a8195f31-5a7e-4f27-976b-5cce7ec15125" />

# [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)

# essai de transmission

<img width="619" height="232" alt="image" src="https://github.com/user-attachments/assets/0eec6ff5-81ab-4c19-8c56-0fbd40c3558a" />


<img width="412" height="318" alt="image" src="https://github.com/user-attachments/assets/68ac9911-15cb-47ca-947d-2bd1e79cb40c" />


Schéma du CC1101

<img width="553" height="364" alt="image" src="https://github.com/user-attachments/assets/5a21c51b-222c-4dc6-87f5-ca3c5cfbea81" />

## montage sur esp

<img width="383" height="622" alt="image" src="https://github.com/user-attachments/assets/ed59fe32-e96f-4ba7-9a85-44c2cb3a6525" />

pas très pratique ; la bibliothèque n'indique pas le brochage pour la transmission (SPI) ; la broche de sélection seule est celle que l'on veut

* D5 SCL fil vert
* D6 MISO fil blanc
* D7 MOSI fil jaune

## montage sur arduino

<img width="760" height="609" alt="image" src="https://github.com/user-attachments/assets/2519123e-bbe7-4711-b6bc-4165b5fde874" />

https://domoticx.net/docs/433mhz-cc1101-transciever/

## avec un petit écran 

Beaucoup de fils à relier ; pour l'écran Un petit écran ST7789 est relié en mode SPI comme le capteur CC1101

* PIN_PLUS 2  ATTENTION ajouter un fil vers la broche 3.3V pour le capteur (rouge)
* TFT_SCLK   3 ATTENTION ajouter un fil vers la broche 13 pour le capteur (vert)
* TFT_MOSI   4 ATTENTION ajouter un fil vers la broche 11 pour le capteur (jaune)
* TFT_RST    5  
* TFT_DC   6
* TFT_CS 7
* PIN_BL 8

<img width="382" height="482" alt="image" src="https://github.com/user-attachments/assets/5c33f641-76b8-4232-af5b-b4654e6f7662" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/board-cc1101-init)

# montage sur écran 

Voir aussi banc de test Flipper ( CYD 2432S028 )

<img width="822" height="466" alt="image" src="https://github.com/user-attachments/assets/fe6b0977-b609-496e-8b51-2b7f91797123" />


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

