8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Il existe une multitude de drones et ils sont malheureusement présents de plus en plus dans l'actualité. J'ai voulu réaliser un "drone à construire" à partir de kits DIY. C'est finalement facile et c'est une bonne expérience pédagogique


# Projet à partir de maquette esp32s3


## Drone esp

voici le circuit imprimé tout prêt 

<img width="419" height="421" alt="image" src="https://github.com/user-attachments/assets/c8aa2b85-835e-48f2-a11c-7d5834397326" />

Les fils d'alimentation sont mal indiqués. Le fil "rouge" n'est pas soudé sur le "+" du circuit. Le mode d'emploi est simple 

<img width="777" height="342" alt="image" src="https://github.com/user-attachments/assets/12538dc1-e35a-4038-b51c-f144086f58d2" />

montage des fils pour voler

<img width="310" height="392" alt="image" src="https://github.com/user-attachments/assets/afd8fc1e-26aa-48be-b38e-ccb521da92d9" />

il existe des supports pour avoir un circuit imprimé plus simple à réaliser

<img width="357" height="365" alt="image" src="https://github.com/user-attachments/assets/20a0b469-600a-4d40-b222-6c2370d6b55a" />

ref https://circuitdigest.com/news/another-take-on-diy-esp32-drone-now-with-popsicle-sticks
# logiciel  du drone

Le projet [chinois](https://docs.espressif.com/projects/espressif-esp-drone/en/latest/index.html) n'est pas complètement documenté. Le logiciel esp drone est libre. Pour l'instant, Gilles et moi avons testé sous l'environnement IDE 4.4 le seul a focntionné avec la maquette mais Gilles progresse rapidement pour réécrire une version Python

lorsque le drone est connecté sur une prise USB 

<img width="540" height="364" alt="image" src="https://github.com/user-attachments/assets/3228f3d1-f3f8-4cac-bdaa-7e32ca450410" />

la dernière ligne "Ready to fly"

<img width="977" height="407" alt="image" src="https://github.com/user-attachments/assets/96fb3d7f-f745-4c72-b989-f28dd1b6286a" />

Pour mettre à jour le logiciel, j'ai pris esptool ; je n'ai pas le bon numéro de chip avec le logiciel fourni

esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 ESP32Drone_Firmware_FlashdownloadTool_0x00.bin

<img width="656" height="469" alt="image" src="https://github.com/user-attachments/assets/ae083073-3705-4dc1-9aa4-bc0aa383535d" />


## interfaces

<img width="360" height="691" alt="image" src="https://github.com/user-attachments/assets/5c3eaf3e-7ff5-4e85-8e3b-d5db044f4b10" />

## Carte d'extension

Un connecteur d'extension existe sur le drone ; pour monter un écran de controle sur 40 et 41

<img width="792" height="748" alt="image" src="https://github.com/user-attachments/assets/01e043f6-dbb3-478c-bad3-e32fb0e59e8c" />

brochage

<img width="420" height="315" alt="image" src="https://github.com/user-attachments/assets/31e97ebd-9d10-44de-826a-511505ebd668" />
test_MPU6050
    i2c = I2C(0, sda=Pin(40), scl=Pin(41))

Projet indien "[litewing](https://circuitdigest.com/litewing)"

<img width="551" height="310" alt="image" src="https://github.com/user-attachments/assets/1e20b237-5845-4fb2-8505-02b89ebf56d8" />

Le projet est bien documenté

<img width="1080" height="201" alt="image" src="https://github.com/user-attachments/assets/5b05419d-42a9-4577-95b8-21d47b87d32d" />

Il utilise le logiciel libre Pycharm

<img width="342" height="147" alt="image" src="https://github.com/user-attachments/assets/f5c24c72-6f51-4d48-8757-d60f96af4737" />


# Projet à partir de maquette esp32s2

L'ensemble du projet est [ICI](https://github.com/arnaudrco/exemples/wiki/Drone)

<img width="303" height="337" alt="image" src="https://github.com/user-attachments/assets/c9228d50-553a-4414-8d5f-7ee2b6daee2d" />


# Ligne de produit

Pendant l'été 2025, nous avons beaucoup discuté sur les différents produits commerciaux et les kits pédagogiques. Nous pouvons tester quelques maquettes pour test. Nous devons définir une ligne de produit pour le prototype que nous développerons 

## drones commerciaux

Beaucoup de drones avec des assemblages de capteurs fournis autour d'un contrôleur de vol sophistiqué https://www.drone-fpv-racer.com/


<img width="456" height="629" alt="image" src="https://github.com/user-attachments/assets/6f307333-276e-494c-b910-d089d5ecbf32" />


# Raspberry pico

Raspberry pico n'a pas de wifi dans sa version de base ; nous sommes intéresse par la programmation en Python de ce [drone](https://timhanewich.medium.com/my-greatest-engineering-accomplishment-the-scout-flight-controller-d8937fb45b24)


<img width="669" height="504" alt="image" src="https://github.com/user-attachments/assets/2e275521-13cf-4f4f-a6d2-4c343f99805b" />


## Arduino

Arduino commence à dater ; mais on peut bâtir un projet de drone avec 

<img width="420" height="622" alt="image" src="https://github.com/user-attachments/assets/6ac31f6d-582b-4f61-89e0-f0a13f3ab96e" />


## M5 Stack

J'avais déjà utilisé les caméras ; très complet en fonctionnalités

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/82e69f20-8e97-498f-acf9-1a993fadb214" />

## Micro Bit

l'environnement de programmation est pratique

<img width="1706" height="887" alt="image" src="https://github.com/user-attachments/assets/f9bad5d9-59a1-44ed-a08b-1b1596a37922" />


# méthode de réflexion

Après l'analyse des produits existants nous devons  définir une ligne de produit 

besoin collectif : 

* un prix raisonnable pour rester sur un équipement collectif
* une application éventuelle service jeunesse SJ26 ou plus tard
* drone avec caméra pour le pilotage FPV ( Fred, Gilles, Arnaud ... )
* développer une télécommande que nous maîtrisons

pour la programmation : avoir plusieurs exemplaires du même type de drone pour ne pas se disperser dans la programmation. Il va être nécessaire d'acheter quelques kits de drones au nom de l'Anumby si on veut progresser sur leur programmation.
 

Projet Anumby [Drone](https://github.com/arnaudrco/exemples/wiki/Drone)

Projet  [générateurs-et-mesures](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)

Pour aller plus loin sur les [ateliers](https://github.com/arnaudrco/exemples/wiki/Proto-204) 