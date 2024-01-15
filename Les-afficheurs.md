8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Les afficheurs sont souvent complexes à utiliser à cause du grand nombre de connexions ou une communication difficile avec l'automate. Heureusement, la documentation est abondante. Nous proposons des montages simples pour les tester ou les utiliser dans des [exemples-ludiques](https://github.com/arnaudrco/exemples) ou en choisissant dans le chapitre ses [capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)


# Tester les afficheurs

les afficheurs que j'ai reçus depuis quelques années ne sont pas fiables ; un module arduino ou esp avec un programme de test est bien pratique ; lorsque c'est possible, un montage sans soudure sur une plaque : je branche et je teste aussitôt

Les branchements sont souvent complexes ; je peux supprimer des fils : dans le code, en notant la broche -1 je n'ai plus besoin de ce fil ; pour un esp32 , j'utilise uniquement 3 fils   

    #define TFT_MOSI 23  // SDA Pin on ESP32
    #define TFT_SCLK 18  // SCL Pin on ESP32
    #define TFT_CS   -1  // Chip select control pin
    #define TFT_DC    2  // Data Command control pin
    #define TFT_RST   -1  // Reset pin (could connect to RST pin)

Le fil CS doit être mis à 0 ; le fil RST est à 1 ; le fil BLK n'est pas relié


# afficheurs dédiés arduino

Les afficheurs dédiés utilisent tous les connecteurs. Il ne va pas rester beaucoup d'entrées disponibles, mais il suffit de l'adapter sur le support uno ou mega ; pour arduino,nous avons réalisé un détecteur de CO2 et plein de jouets faciles à monter [un détecteur de CO2 avec un écran arduino](https://github.com/arnaudrco/festisol/blob/main/co2/read-me-CO2.pdf) avec une calibration automatique ou manuelle

![domotique](https://github.com/arnaudrco/festisol/blob/main/co2/co2.png)

Le réglage des écrans pour avoir une interface tactile n'est pas simple. Chaque écran utilise des sorties particulières mais une librairie est très pratique : MCUFRIEND_kbv et l'exemple de code TouchScreen_Calibr_native fournit les bonnes sorties en l'utilisant avec son écran

![domotique](https://github.com/arnaudrco/festisol/blob/main/co2/calibration.png)

# matrices de diodes

afficheurs à matrices de diodes (max7219)

![max7219](https://github.com/arnaudrco/exemples/blob/main/max7219.gif)

# afficheurs avec deux fils de commande ( protocole I2C)

![i2c](https://github.com/arnaudrco/exemples/blob/main/i2c.png)

Ce sont des afficheurs très faciles avec peu de connexions comme les afficheurs organiques (OLED) pour réaliser un [minage-de-duino-coins](https://github.com/arnaudrco/exemples/tree/main/esp32-duino-oled) qui affiche la vitesse (hash-rate) et le nombre de partage (#share)

![i2c](https://github.com/arnaudrco/exemples/blob/main/ic2.png)

Une  [boucle-de-courant](https://github.com/arnaudrco/exemples/blob/main/read-me-boucle-de-courant.pdf) ou de la [domotique](https://github.com/arnaudrco/exemples/blob/main/read-me-domotique.pdf) avec des afficheurs à segments sans soudure ni programmation

![domotique](https://github.com/arnaudrco/exemples/blob/main/domotique.png)

Les afficheurs sont très ludiques pour tester des capteurs comme le capteur de gestuelle adps9960 : il indique les mouvements de la main ou du doigt : une flèche sur l'afficheur pour indiquer le déplacement

![gestuelle](https://github.com/arnaudrco/exemples/blob/main/geste.png)

un gros rond ou un petit sur l'afficheur pour indiquer le rapprochement ou l'éloignement

## adps9960

![gestuelle](https://github.com/arnaudrco/exemples/blob/main/gestuelle.png) 

Nous pouvons aussi l'utiliser pour faire de la colorimètrie ( rubrique capteurs )

# afficheurs avec trois fils de commande

## écran Nokia 5110

Les écrans Nokia se branche directement sur la plaque de montage en repérant la masse GND sur l'écran et arduino avec un exemple de code de test  [ici](https://github.com/arnaudrco/exemples/tree/main/clique-et-test/board)

![co2](https://github.com/arnaudrco/exemples/blob/main/clique-et-test/board_5110_ccs811_rco/co2.png)

voir d'autres capteurs sur https://github.com/arnaudrco/exemples/wiki/Capteurs

Les afficheurs ili9341 utilisent 3 fils ( protocole SPI). Ne pas oublier de mettre les autres fils sur la masse ( état 0 ) ou la tension (3V pour l'état 1) en suivant les exemples.

https://github.com/arnaudrco/exemples/blob/main/clique-et-connect/esp8266-weather-station-StEtienne/read-meteo.pdf

Les afficheurs utilisent 3 fils de commande avec un protocole maitre/esclave (SPI) de dialogue entre un automate maitre et un afficheur esclave avec une horloge (CLK), une donnée de sortie du maitre vers l'esclave ( Master Output Slave In : MOSI/SDA), et une validation (CS pour Chip Select). D'autres commandes sont  reliées à l'automate : une mise à zero ( RST ou RES ) et une validation de donnée ( DS ). 

![spi](https://github.com/arnaudrco/exemples/blob/main/afficheur.png)

Nous proposons 3 exemples avec des librairies différentes très pratiques

Une fois la librairie installée, n’hésitez pas à essayer les exemples proposés très ludiques

FabGl ne s'utilise qu'avec un esp32 mais il permet de réaliser des afficheurs à distance sur des écrans [VGA](https://github.com/anumby-source/jouets/blob/main/affichage-a-distance/read-me-affichage.pdf)

## bibliothèque eSPI

Le fichier User_Setup.h est mis à jour dans les exemples >>

[écran de grande taille ST7789](https://github.com/arnaudrco/exemples/tree/main/TFT_7789_Mandlebrot)

[écran de petites taille ST7735](https://github.com/arnaudrco/exemples/tree/main/TFT-7735-128-160)

[écran de grande taille ST7789 sur esp32](https://github.com/arnaudrco/exemples/blob/main/esp-graphicstest/st7789-esp32/st7789-esp32.ino)

## bibliothèque Adafruit

https://github.com/arnaudrco/exemples/tree/main/esp-graphicstest

Pas très pratique : il faut trouver le répertoire de la bibliothèque Adafruit

![image](https://github.com/arnaudrco/exemples/assets/90700891/14e8b219-60ff-4b4f-8ecd-e0eb110f7523)

j'ai modifié ensuite le fichier de description pour trouver le bon afficheur 

![image](https://github.com/arnaudrco/exemples/assets/90700891/9faf05cb-dc07-4d3a-a949-b0382ec97710)


## bibliothèque FabGl

https://github.com/arnaudrco/exemples/blob/main/esp-Sprites/read-me-sprites.pdf

## bibliothèque pour SSD1306

Des démonstrations de menu avec cette bibliothèque qui gère d'autres écrans comme l'[écran TFT_ili9341_demo ](https://github.com/arnaudrco/exemples/tree/main/TFT_ili9341_demo)

### bibliothèque pour pico

le raspberry pico a une bibliothèque pour les écrans ili9341 en python

https://github.com/rdagger/micropython-ili9341/tree/master

le raspberry pico n'a pas encore de version Adafruit ; pour réaliser un oscilloscope , j'ai pris U8g2lib

    #include <U8g2lib.h>

Je précise mon écran : pour un écran organique très faible consommation (OLED) SCL pin 5 et SDA pin 4  

    U8G2_SSD1306_128X64_NONAME_F_HW_I2C u8g2(U8G2_R0, /* reset=*/ U8X8_PIN_NONE);

1. [Afficheurs-autonomes](https://github.com/anumby-source/developpement-voiture/wiki/Afficheurs-autonomes)
* [afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110)
* [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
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