8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Comment se protéger d'attaques ? Connaitre les modes d'action ? Ecouter et reproduire un signal comme flipper le dauphin pour refaire une télécommande ? 

# essai d'un appareil

Demande de Marine : "j'ai un gadget qui émet un signal 2.4G ; je voudrais détecter quand le signal est ON/OFF (et utiliser cette détection pour créer un interprète morse" ; le récepteur que j'ai ( un AD8318) ne semble pas fonctionner

<img width="915" height="653" alt="image" src="https://github.com/user-attachments/assets/739c9803-cb09-4154-8e10-7e6038a8ac3d" />


Il existe des modèles commerciaux relativement chers ( 300 € pour flipper ). Il existe des cartes spécifiques ( 30€ pour Marauder avec quelques capteurs ) ; en utilisant simplement une carte très économique très répandue ( moins de 10€ ) . A nous Copibara, Nemo, Bruce, Shark, Marauder, et autres !

<img width="822" height="644" alt="image" src="https://github.com/user-attachments/assets/a0cb07f3-56b9-4a29-9fcf-d14003089fc4" />


# [Bancs de test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test)

# outils flipper

Le flipper zéro est un outil de "hacker" . Mais il peut aussi nous aider. Il existe de multiples outils indépendants de test pour différentes gammes RFID, IR, WIFI .. Ici tout est regroupé. Pour faire des doubles de télécommande, c'est pratique.  Merci à Franco pour son aide. 

un petit tamagochi https://www.kickstarter.com/projects/flipper-devices/flipper-zero-tamagochi-for-hackers

<img width="778" height="429" alt="image" src="https://github.com/user-attachments/assets/21561dc5-285b-47ca-8996-97b5c631578e" />

https://boutique.ed-diamond.com/home/1668-hackable-magazine-51.html

alternatives https://www.zdnet.com/article/meet-hackbat-an-open-source-more-powerful-flipper-zero-alternative/

<img width="628" height="326" alt="image" src="https://github.com/user-attachments/assets/8f8d2661-d1ac-491a-a753-4a5019820fcd" />

# Construire son propre système

## capteurs (I2C)

Les capteurs sont à ajouter  : pour les 2 prises I2C je peux ajouter jusqu'à 127 capteurs 

<img width="501" height="314" alt="image" src="https://github.com/user-attachments/assets/f5ba949a-3a9a-4e17-bd69-683c8e49b1d9" />

## antenne GPS 

Le capteur est branché avec le même connecteur (alimentation VCC, GND et communication RX TX)

<img width="520" height="496" alt="image" src="https://github.com/user-attachments/assets/714b98fc-8692-4e1d-a89b-a21b93401159" />

Le schéma trouvé sur le site du constructeur a une erreur : TX est le fil jaune et RX est noir ; les adresses sont modifiables dans le menu GPS de Bruce sinon ; marche parfaitement aux Muses ! Lorsque le GPS est accroché, la LED rouge clignote 

<img width="601" height="650" alt="image" src="https://github.com/user-attachments/assets/09967dfd-9e74-4c98-9ca3-89c62074d76c" />


## Marauder 

 Marauder est le micrologiciel qui équipe les cartes de dev qui se "pluguent" sur les broches GPIO du flipper.

<img width="337" height="448" alt="image" src="https://github.com/user-attachments/assets/de3ca3d0-eafc-458e-8082-de74a98812de" />

### installation logiciel

espwebtool est peu pratique 

<img width="1095" height="453" alt="image" src="https://github.com/user-attachments/assets/ffd4cbef-84fa-4d7b-8fcc-d7df15d5d6be" />

code [ICI](https://github.com/justcallmekoko/ESP32Marauder/releases/tag/v1.9.1)

l'installation avec webtool fr4nkfletcher est celle que je préfère

    https://fr4nkfletcher.github.io/Adafruit_WebSerial_ESPTool/

<img width="800" height="488" alt="image" src="https://github.com/user-attachments/assets/94460a3a-17c0-4e85-a65d-63fb77a2958e" />



## Bruce

 j'utilise la commande esptool ; une simple carte avec un écran 240 x 320 pixels (2432S028) suffit ! [ICI](https://github.com/arnaudrco/exemples/blob/main/Bruce-CYD-2432S028.bin)

    esptool.py --port /dev/ttyACM0 write_flash 0x00000 Bruce-CYD-2432S028.bin

<img width="640" height="374" alt="image" src="https://github.com/user-attachments/assets/c8b2e6de-ecec-4b45-afd7-5e5ea43130f1" />

### Ref 

BruceDevices https://github.com/BruceDevices/firmware/tree/main

## capibarazero ( en cours )

<img width="281" height="292" alt="image" src="https://github.com/user-attachments/assets/1f8e18eb-cf30-4091-a647-cb24aedc74c8" />

https://capibarazero.com/docs/esp32_s3/boards/ESP32S3

Pour enregistrer le logiciel 

    https://flash.capibarazero.com/

<img width="522" height="240" alt="image" src="https://github.com/user-attachments/assets/fb69f03d-de0d-4f06-8427-85ab4932b3c1" />

Pour IR



<img width="732" height="438" alt="image" src="https://github.com/user-attachments/assets/4f3d40f5-ebe8-4c6c-83fd-5487bb0c21ee" />

### capteurs Bruce

<img width="617" height="497" alt="image" src="https://github.com/user-attachments/assets/70737b45-c1f3-40c7-8e38-df90a6feb511" />

### Telecommande IR

<img width="387" height="391" alt="image" src="https://github.com/user-attachments/assets/6c439b30-4240-4f0b-ad61-faa4b2f80f09" />

### capteurs Capibara

<img width="686" height="386" alt="image" src="https://github.com/user-attachments/assets/9d3b1f4e-b584-4dd0-908e-a9ff10a075c8" />


# Autres liens

* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [pico](https://github.com/anumby-source/raspberry-pico/wiki)
* [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki)
