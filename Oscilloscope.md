8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpemenrcot-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

# Oscilloscope low tech

J'ai trouvé des montages d'oscilloscope connecté sur téléphone android sans les codes sources et avec une application avec publicité à télécharger en s'inscrivant ; du coup, j'ai repris un code un peu ancien pour avoir l'oscilloscope le plus simple possible :  le signal d'entrée pin 13 et clic ça marche !

![image](https://github.com/arnaudrco/exemples/assets/90700891/7121eb4f-ef3b-4de4-a7e7-8a9095623eab)

Le petit afficheur est monté pin 25 en face de SCK (horloge) et c'est tout ; code [ici](https://github.com/arnaudrco/exemples/tree/main/board-oscillo)

# Oscilloscope high tech

réalisez votre oscilloscope ne me paraissait d'abord qu'un thème pour faire des jouets : mes premières réalisations étaient amusantes mais peu performantes ; avec des contrôleurs à 200 MHz, les fréquences d'acquisition sont excellentes et nous voulons avec Gilles et Etienne regarder des oscilloscopes performants avec des FPGA .. tout en s'amusant

![image](https://github.com/arnaudrco/exemples/assets/90700891/5c3f44bf-fc7f-4dc5-b5ae-29054cf0ffc5)

C'est une horreur à programmer ; des solutions libres commencent à apparaître et des kits économiques

![image](https://github.com/arnaudrco/exemples/assets/90700891/53409df3-5ac5-4368-8474-4cd97d00f592)

Projet en cours.

# réalisez votre oscilloscope 

avec un  [arduino](https://www.hackster.io/sainisagar7294/arduino-nano-20khz-pocket-sized-digital-oscilloscope-39e28b)


https://github.com/arnaudrco/exemples/assets/90700891/ae2f7c05-7e1d-4b86-8564-9793db80e1d9

Avec un esp32 code [ici](https://github.com/TheAmadeus25/Oscilloscope32/tree/master)

![image](https://github.com/arnaudrco/exemples/assets/90700891/e1f51ec2-75f4-4f9d-ae43-017fb7fce7c4)

# réalisez votre oscilloscope sans soudure !

Avec un esp 8266 [montages](https://github.com/anumby-source/jouets/wiki/Montages) sans soudure en clipsant un afficheur oled ( pin GND esp sur pin GND esp ) code [ici](https://github.com/anumby-source/jouets/blob/main/oscillo/oscillo-ssd1306/oscillo-ssd1306.ino)

* TRIGGER_ENABLE_PIN       6  >>  pour valider l'acquisition d'une trame ( trigger )
* SCREEN_UPDATE_ENABLE_PIN 7  >> pour figer l'écran

J'utilise les librairies graphiques toutes faites (GFX) ; cliquez sur installer

![image](https://github.com/arnaudrco/exemples/assets/90700891/373c043f-b073-4ad1-8924-e378e42a49a2)

La librairie Adafruit n'est pas simple 

![image](https://github.com/arnaudrco/exemples/assets/90700891/84f5cd1a-cf0a-42c9-81fa-5c40fa97121a)

Le fichier est à modifier dans [adafruit_xxx](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#biblioth%C3%A8que-adafruit)

## référence non testée

Je peux construire mon oscillo avec un arduino ou un esp [source]( https://circuitdigest.com/microcontroller-projects/diy-esp32-oscilloscope) 
![image](https://github.com/arnaudrco/exemples/assets/90700891/d13d143d-b7c7-424e-a786-734e7c8cc9db)

## avec un rasberry pico 


https://github.com/arnaudrco/exemples/assets/90700891/5ccf9408-5b1a-47bc-aaac-029b51142d61

## avec un convertisseur numérique rapide

Une entreprise bulgare propose un convertisseur numérique analogique ( ADC ) travaillant à 100 MHz

![image](https://github.com/arnaudrco/exemples/assets/90700891/45161f04-a07b-44b5-9a20-cedabb25ab47)

Et voila un nouvel oscillo tout neuf [source](https://forum.lvgl.io/t/100-mhz-oscilloscope-with-raspberry-pi-pico-lvgl-v8-and-micropython/5669)

![image](https://github.com/arnaudrco/exemples/assets/90700891/8b587169-c1b7-4469-b5db-1cee641d6d8f)

## avec un raspberry pi

Non testé. Un petit chapeau (hat) pour un raspberry pi pour avoir 4 entrées avec 4 convertisseurs analogiques vers digital (ADC)

![image](https://github.com/arnaudrco/exemples/assets/90700891/45c98743-c079-49b6-b122-1f40d0ed3181)


Pages connexes
1. [Math](https://github.com/anumby-source/jouets/wiki/Math)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Éolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)