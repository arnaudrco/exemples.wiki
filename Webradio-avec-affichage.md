8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# Écran OLED

Le montage se fait sans soudure ; un fil de masse relie l'entrée OLED et la masse ESP ; c'est tout !

<img width="672" height="748" alt="image" src="https://github.com/user-attachments/assets/739f48e2-2539-4043-adc1-a25a7561a1cd" />

[CODE](https://github.com/arnaudrco/exemples/blob/main/S3-jack/jack-oled/README(2).MD)

lire aussi [Webradio](https://github.com/arnaudrco/exemples/wiki/Webradio)

Il existe de nombreux tutos sur internet pour réaliser une radio internet ; que faire si cela ne marche pas ou si je n'ai pas exactement les bons composants, ou que l'un des composants soit défectueux ? J'ai ajouté une rubrique "comprendre" en fin de page bien pratique 

https://github.com/user-attachments/assets/945c3bb9-92b5-4fbe-8e1d-ea5ba34b064a

# Comprendre le montage

Le tuto le plus détaillé est en chinois ! Lire [macsbug](https://macsbug.wordpress.com/2022/08/20/web-radio-esp32-2432s028-i2s/) ; j'ai ajouté des explications pour le cablage

Pas facile d'utiliser la sortie série I2S ! Il faut absolument tester cette bibliothèque : elle est géniale et avec un [wiki](https://github.com/schreibfaul1/ESP32-audioI2S/wiki)

https://github.com/schreibfaul1/ESP32-audioI2S

<img width="676" height="107" alt="image" src="https://github.com/user-attachments/assets/10f447ec-ab11-46eb-8fff-f4f9506d7a64" />

https://github.com/arnaudrco/exemples/blob/main/WebRadio_ESP32_2432S028R_P.zip



<img width="493" height="317" alt="image" src="https://github.com/user-attachments/assets/657ab3cf-1375-4c01-a3fb-20fef5d4b56a" />


## câblage  

Les interfaces I2S sont nombreuses 

<img width="372" height="406" alt="image" src="https://github.com/user-attachments/assets/e191d93b-4513-40eb-9f97-53a2fd038774" />

les fils relient les broches 17, 22

<img width="126" height="215" alt="image" src="https://github.com/user-attachments/assets/d48bbae0-a772-4177-993e-11ae23aff698" />


<img width="498" height="294" alt="image" src="https://github.com/user-attachments/assets/6717ae3a-bf4e-4749-91aa-b38bb39a8678" />

arrière de la carte

<img width="451" height="769" alt="image" src="https://github.com/user-attachments/assets/82d08937-835d-4367-88d0-eb2fdbb8e58e" />

## câblage par le connecteur d'extension

la carte est livrée avec un cable

<img width="52" height="181" alt="image" src="https://github.com/user-attachments/assets/482280c2-6a08-4b24-85cc-1610d35fd007" />

alimentation de la carte jack par le connecteur d'extension

<img width="649" height="451" alt="image" src="https://github.com/user-attachments/assets/1ce6dcc3-d252-4e1e-9fd7-af20e0305eb0" />

de même pour GPOI 27

<img width="649" height="451" alt="image" src="https://github.com/user-attachments/assets/55ffc53f-a51d-4ea4-b25b-68d930aa07df" />

## montage de l'interface jack ou HP

<img width="460" height="270" alt="image" src="https://github.com/user-attachments/assets/f9488290-c2d2-4169-bfdc-c1dd36e5aee7" />


## [montage](https://github.com/anumby-source/jouets/wiki/Montages)

Le montage est difficile : il remplace les anciens montages avec un "gros" rasberry ; suppose d'avoir suffisamment de mémoire et un convertisseur ; très économique. Je propose de tester d'abord le convertisseur (I2S) en fin de page ; avec l'ajout d'une mémoire rapide ([PSRAM](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)), le son est "stocké" et la restitution plus fluide 

### RAM "[psram](https://www.upesy.fr/blogs/tutorials/get-more-ram-on-esp32-with-psram)" 

Pas facile ; on peut ajouter de la mémoire sur l'écran

<img width="510" height="459" alt="image" src="https://github.com/user-attachments/assets/53f40dc7-3145-4f75-a665-c6ea5a5f29d8" />

    clock (GPIO17)
    chip select (GPIO16)

Lire le montage RAM et prise JACK https://github.com/hexeguitar/ESP32_TFT_PIO/blob/main/README.md

<img width="684" height="473" alt="image" src="https://github.com/user-attachments/assets/91f33d50-386d-43df-b711-66b5d8af86d8" />


Pas facile de savoir si la mémoire (  pseudo statique RAM ) est présente ; pour le module esp32 n16r8 sélectionnez OPI et la carte ESP32 S3 DEV ; le code indique la présence de la mémoire

<img width="596" height="704" alt="image" src="https://github.com/user-attachments/assets/957ddc22-787e-44e6-a2b5-d01a8194f17f" />

[code perso de test ICI](https://github.com/arnaudrco/exemples/blob/main/SPI-RAM/SPI-RAM.ino) 

<img width="766" height="183" alt="image" src="https://github.com/user-attachments/assets/a4f4a1ae-1769-42b6-b1aa-b6babb44fdc6" />

ESP-ROM:esp32s3-20210327
Build:Mar 27 2021
rst:0x1 (POWERON),boot:0x28 (SPI_FAST_FLASH_BOOT)
SPIWP:0xee
mode:DIO, clock div:1
load:0x3fce2820,len:0x116c
load:0x403c8700,len:0xc2c
load:0x403cb700,len:0x3108
entry 0x403c88b8

    La PSRAM est correctement initialisée

<img width="407" height="97" alt="image" src="https://github.com/user-attachments/assets/44f27aa7-5873-4502-a24c-694c1e812647" />

# Liens

* [Webradio](https://github.com/arnaudrco/exemples/wiki/Webradio)