Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

Boitier pour mesurer de Fred de Bures avec testeur de composants, [alimentation](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck#alimentation-maison), [oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope) ..

<img width="338" height="237" alt="image" src="https://github.com/user-attachments/assets/52d0cf9a-bdb6-4a1a-aff1-b46054c0dbe3" />

Cela ne suffit pas ! Pour des [robots](https://github.com/anumby-source/developpement-voiture/wiki) des [drones](https://github.com/arnaudrco/exemples/wiki/Drone), de la [domotique](https://github.com/arnaudrco/exemples/wiki/Domotique) : lorsque l'on monte un projet, de nombreux composants sont utilisés : télécommande, contrôleur, accéléromètre

# Antenne

avec une antenne 433 MHz

<img width="476" height="402" alt="image" src="https://github.com/user-attachments/assets/a0eaa712-0679-4eeb-a05e-0db29d712719" />

avec un simple fil

<img width="321" height="274" alt="image" src="https://github.com/user-attachments/assets/78a338f7-9008-4b89-ac0d-a6ccbdac481a" />


## TOS

Le TOS (taux d'onde stationnaire) mesure l’adaptation de l’antenne à votre poste : tos-mètre intercalé entre les deux 

<img width="474" height="355" alt="image" src="https://github.com/user-attachments/assets/372f687c-b717-48cb-b5b7-a2f4f0f5278d" />

source http://nwatl.free.fr/Content/radio/tos.htm

## analyse vectorielle NanoVNA

<img width="647" height="540" alt="image" src="https://github.com/user-attachments/assets/a6049ca2-0fd8-4490-bf8a-b11f2ba2fda4" />

Nano a 2 ports noté CH0 (port 1) et CH1

<img width="474" height="246" alt="image" src="https://github.com/user-attachments/assets/bbad9d68-ed7c-4bed-8c55-62aef0faa365" />

    S11 est le coefficient de réflexion à l’entrée 
    S21 est le coefficient de transmission du port 1 vers le port 2 

Une valeur de S11 très négative en dB indique une faible réflexion ; une valeur de S21 proche de 0 dB indique une faible perte de transmission. Pour passer sur un adaptateur coaxial

<img width="393" height="362" alt="image" src="https://github.com/user-attachments/assets/743be69e-66fc-4fa3-8e91-6c35f918b521" />


<img width="340" height="262" alt="image" src="https://github.com/user-attachments/assets/c16c511c-05e9-4e79-952b-1686ec5a33ea" />

pour installer le logiciel NanoVNA-Saver

    pipx install git+https://github.com/NanoVNA-Saver/nanovna-saver

<img width="442" height="176" alt="image" src="https://github.com/user-attachments/assets/f02ab43b-13ba-48a9-b712-413da14e7f43" />

pour installer Qt

    sudo apt update
    sudo apt install libxcb-cursor0

NanoVNA Saver est un logiciel multiplateforme qui relie un NanoVNA à un ordinateur pour afficher et analyser les mesures, effectuer des balayages plus détaillés et enregistrer les données au format Touchstone (.s1p/.s2p). Il propose notamment des graphiques Smith, phase et ROS, des marqueurs et une fonction TDR pour mesurer des câbles

Cliquez pour connecter

<img width="257" height="179" alt="image" src="https://github.com/user-attachments/assets/9ea237ba-8542-4f1b-a0c2-f864c1a2d728" />

## calibration

Pas facile avec le manuel ; j'tulise l'assistant de calibration avec les bouchons "LOAD" ( résistance 30 ohms ) "OPEN" et "SHORT" ( court circuit )

<img width="285" height="277" alt="image" src="https://github.com/user-attachments/assets/028c408a-0715-4f47-a8ce-9948f66be187" />

https://nanovna.com/?page_id=2

# Scanner de fréquence

# radio logicielle

<img width="575" height="341" alt="image" src="https://github.com/user-attachments/assets/16c69184-92c9-4039-a32d-3b892e38fa1a" />

boîtier de la radio

<img width="583" height="335" alt="image" src="https://github.com/user-attachments/assets/738c572a-b0cc-4837-bdb7-182a3e56c100" />


# par logiciel avec une clé USB

Comment voir le signal a très haute fréquence ? Une [radio](https://github.com/anumby-source/jouets/wiki/Radio-num%C3%A9rique) est bien pratique ; j'ai testé un logiciel gratuit  ; appuyer sur le bouton pour faire défiler le signal [LORA](https://github.com/arnaudrco/exemples/wiki/LORA)

<img width="790" height="595" alt="image" src="https://github.com/user-attachments/assets/b787f60a-6ea0-47bd-98bc-c2cf3cc633f9" />

Lire [radio logicielle](https://github.com/anumby-source/jouets/wiki/Radio-num%C3%A9rique) 

# [Banc-de-test-microphone-I2S](https://github.com/anumby-source/jouets/wiki/Banc-de-test-microphone-MEMS)

<img width="823" height="583" alt="image" src="https://github.com/user-attachments/assets/f6f2be48-034a-47c0-b50f-c4f4750fbffd" />

Le fonctionnement du bus I2S a été testé avec un microphone très sensible INMP441 ; pour les 2 signaux SD ( serial data ) et WS ( mots transmis ) le signal a une fréquence de 174 KHz et 17 KHz respectivement ; lire [banc-de-test-microphone-I2S](https://github.com/anumby-source/jouets/wiki/Banc-de-test-microphone-MEMS)


# [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)

Les pannes sont souvent mystérieuses ; pour accéder à de multiples capteurs je propose des réalisations simples sans soudure pour les tester indépendamment. 

# Bancs de test

Comment écouter ou reproduire tous les signaux de commande ou de communication ? Pas d'unique solution ; arduino a des bibliothèques fournies ; on peut facilement construire un montage adapté pour différentes bande de réception ou tester des matériels comme les [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs)

* IR voir [télécommande](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR) 
* rfid et nfc ( 13.56 MHz, 125 KHz ) voir [escape game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* I2C [banc de test BNO](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)
* [oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
* [Télémètre](https://github.com/arnaudrco/exemples/wiki/Telemetre) à partir de capteurs (VL53L0X ou autres)
* [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs) 
* [GPS](https://github.com/arnaudrco/exemples/wiki/Capteurs#gps)

Un [Télémètre](https://github.com/arnaudrco/exemples/wiki/Telemetre) VL53L0X par calcul de temps de vol a des distances de mesure maximales très différentes : 50 cm à 2 m suivant les modèles ; le banc de test affiche directement la distance sur un écran OLED

Comment connaître le code émis par cette télécommande ? un écran, un arduino et un récepteur 433 MHz suffisent ; après un test des polices de caractères ("DEADBEEF") , il imprime la valeur lue en décimal "1364" pour la touche et le protocole utilisé par la bibliothèque ( à gauche l’émetteur ; à droite le récepteur pour arduino )

<img width="722" height="532" alt="image" src="https://github.com/user-attachments/assets/ad1d2a2d-d810-4219-a8ec-357aafb8a533" />


Code [scanner](https://github.com/anumby-source/developpement-voiture/tree/main/scanner) 433MHz 

2 exemples d'utilisations des bibliothèques arduino pour commander un servomoteur ou des interrupteurs

[IRremote](https://github.com/anumby-source/developpement-voiture/tree/main/IR_servo9_IR10) est capable de lire et d'envoyer tous les signaux IR des protocoles Sharp, JVC, LG / LG2, NEC / Onkyo / Apple, Panasonic / Kaseikyo, RC5, RC6, Samsung, Sony, (Pronto), BangOlufsen, BoseWave, Lego, Whynter, FAST, MagiQuest, Velux, Universal Pulse Distance, Pulse Width.

https://docs.arduino.cc/libraries/irremote/

[RCswitch](https://github.com/anumby-source/developpement-voiture/tree/main/RCswitch) utilise tous les appareils 433/315Mhz sur Arduino, ESP8266/ESP32 ou Raspberry Pi

De nouveaux bancs de test en cours avec [boussole-gyroscope-BNO055](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)

# Test de composants

<img width="696" height="669" alt="image" src="https://github.com/user-attachments/assets/ed847d1d-6d23-4651-9db3-74f111b686e3" />

Lire [BNO055](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)

# analyseur WIFI

<img width="266" height="384" alt="image" src="https://github.com/user-attachments/assets/182fb068-e027-47b8-a1f9-be48629d655b" />

# [banc de test PSRAM](https://github.com/arnaudrco/exemples/wiki/Webradio#ram-psram)

Comment ajouter un bloc de mémoire, savoir si elle est bien présente dans un contrôleur,  savoir utiliser cette mémoire ? Exemple [ici](https://github.com/arnaudrco/exemples/wiki/Webradio#ram-psram) 

<img width="655" height="278" alt="image" src="https://github.com/user-attachments/assets/6e92be3b-efbf-42de-a4b8-b50e01c74f94" />

Plan de montage

<img width="759" height="350" alt="image" src="https://github.com/user-attachments/assets/52244c91-227e-4e06-96c6-a4ff90138bcd" />

https://pcbartists.com/design/embedded/esp32-psram-schematic-notes/

# lecteur de [morse](https://github.com/anumby-source/raspberry-pico/wiki/Morse)

Salut Arnaud,

Un petit message pour te dire, après tout ce temps, j'ai réussi!
https://www.youtube.com/watch?v=aD0d1QbezqM
L'esp32 a vraiment été la clé, ça m'a tellement simplifier la vie!
Merci pour toute l'aide et les liens!

Bonne journée!


* [morse](https://github.com/anumby-source/raspberry-pico/wiki/Morse)
* [Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper)
* [Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech) dans le wiki  [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires) dans le wiki  [Festisol](https://github.com/arnaudrco/festisol/wiki)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois) dans le wiki [Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)

Pour aller plus loin sur les ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204

