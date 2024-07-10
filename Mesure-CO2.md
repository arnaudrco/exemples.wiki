8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Souvent nous n'ouvrons pas suffisamment les fenêtres ou nous restons enfermés avec un niveau de CO2 important . Il est facile de le mesurer avec un afficheur à 4 digits ( TM1637 ), un écran tactile interactif ou lire le capteur connecté à notre réseau domotique

# capteur réalisé par l'Anumby pour une école

- Microcontrôleur : ESP32, doté de capacités Wifi, Bluetooth
- Capteur CO2 de technologie NDIR (Non Dispersive Infra Red) réputée fiable et suffisamment précise pour nos usages (précision 50 ppm). Modèle MH-Z19 de chez Winsen.
- Afficheur écran OLED 0,96’’
- Led adressable (réglage couleur et luminosité par software)
- Alimentation USB 5V (type chargeur téléphone)

![image](https://github.com/arnaudrco/exemples/assets/90700891/6bda5549-9222-4159-bba9-029795469c48)

le projet est disponible [ICI](https://github.com/arnaudrco/exemples/blob/main/Description%20Atelier%20Coll%C3%A8ge.docx)



# Mesure CO2 simple

Un arduino uno, un afficheur relié sans soudure sur les pins 2,3,4,5 et un capteur MHZ19D sur les pins A4 (TX) et A5 (RX). Il faut attendre la stabilisation du capteur plusieurs minutes. Ici un taux de CO2 de 659 ppm après 2 minutes de mise en route qui va se stabiliser en extérieur vers 500 ppm.

![image](https://github.com/arnaudrco/exemples/assets/90700891/a916fd4a-5ce6-4e86-99e4-7e475618266d)

Le code est disponible [ICI](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/mhz19/mhz19.ino)
# Mesure CO2 avec un écran tactile

nous utilisons un écran spécifique arduino

![image](https://github.com/arnaudrco/exemples/assets/90700891/207153ca-e3a1-4d0d-a668-ee928a1482e9)

le capteur CO2

![image](https://github.com/arnaudrco/exemples/assets/90700891/29aae16e-f7e6-414e-9bba-90722005f8e8)

branchement côté capteur

![image](https://github.com/arnaudrco/exemples/assets/90700891/b10f6b99-0c41-48b8-803f-72a167f1ab03)

Les afficheurs sont [ICI](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#afficheurs-d%C3%A9di%C3%A9s-arduino)

![image](https://github.com/arnaudrco/exemples/assets/90700891/46b53b3a-b18c-410e-9422-24d4f743ab80)


Le code est disponible [ICI](https://github.com/arnaudrco/festisol/blob/main/co2/co2.ino)

# version domotique

![image](https://github.com/arnaudrco/exemples/assets/90700891/6cf6301d-16aa-42ac-a177-918d4a4a8f8f)


Pages connexes
1. [Math](https://github.com/arnaudrco/exemples/wiki/Mesure-CO2)
1. [Générateur-de-signaux](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateur-de-signaux)
1. [Convertisseur-de-tension-:-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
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
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
