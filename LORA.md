8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# LORA programmé en python

## avec un pico

<img width="399" height="560" alt="image" src="https://github.com/user-attachments/assets/68a2ef64-c237-45b5-8669-5568caec18f3" />


from lora_e220 import LoRaE220, print_configuration, Configuration
from lora_e220_constants import FixedTransmission, RssiEnableByte
from lora_e220_operation_constant import ResponseStatusCode
from lora_e220 import LoRaE220
from machine import Pin
from machine import UART
import time

uart = UART(1, 9600)
lora = LoRaE220('400T22D', uart, aux_pin=15, m0_pin=21, m1_pin=19)

code = lora.begin()
print("Initialization: {}", ResponseStatusCode.get_description(code))

# Set the configuration to default values and print the updated configuration to the console
# Not needed if already configured
configuration_to_set = Configuration('400T22D')
configuration_to_set.ADDH = 0x00 # Address of this sender
configuration_to_set.ADDL = 0x02 # Address of this sender
configuration_to_set.CHAN = 5 # Channel of this sender
configuration_to_set.TRANSMISSION_MODE.fixedTransmission = FixedTransmission.FIXED_TRANSMISSION
# # To enable RSSI, you must also enable RSSI on receiver
configuration_to_set.TRANSMISSION_MODE.enableRSSI = RssiEnableByte.RSSI_DISABLED
code, confSetted = lora.set_configuration(configuration_to_set)
# 
code, configuration = lora.get_configuration()
print("Retrieve configuration: {}", ResponseStatusCode.get_description(code))
print_configuration(configuration)

counter = 0

while True:
  counter = counter + 1
  print("send message:", counter)
  #lora.send_transparent_message(str(counter))
  #code = lora.send_fixed_message(0, 3, 23, "Hello LoRa")
  lora.send_fixed_message(0, 3, 5, '0-3-5:' + str(counter))
  #data = {'key1': 'value1', 'key2': 'value2'}
  #code = lora.send_transparent_dict(data)
  print("Send message: {}", ResponseStatusCode.get_description(code))
  #time.sleep(.2)
  #lora.send_fixed_message(0, 3, 23, 'pippo0-3-23' + str(counter))
  #print("Send message: {}", ResponseStatusCode.get_description(code))
  time.sleep(2)

https://domoticx.net/docs/lora-communication-advanced/

## avec un esp

<img width="743" height="510" alt="image" src="https://github.com/user-attachments/assets/f1180e82-3994-4e0d-9cb8-57dba62aed66" />

https://github.com/xreef/EByte_LoRa_E220_micropython_library

# Création d'un point d'accès

Gateway installé à Orsay

<img width="638" height="441" alt="image" src="https://github.com/user-attachments/assets/da90ab60-4d8a-488d-965a-60fcbb6adeef" />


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

