8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# Bancs de test

Comment écouter ou reproduire tous les signaux de commande ou de communication ? Pas d'unique solution ; arduino a des bibliothèques fournies ; on peut facilement construire un montage adapté pour différentes bande de réception ou tester des matériels comme les [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs)

* IR voir [télécommande](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR) 
* rfid et nfc ( 13.56 MHz, 125 KHz ) voir [escape game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* I2C [banc de test BNO](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)
* [oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
* [Télémètre](https://github.com/arnaudrco/exemples/wiki/Telemetre) à partir de capteurs (VL53L0X ou autres)
* [afficheurs](https://github.com/arnaudrco/exemples/wiki/Afficheurs) 

Un [Télémètre](https://github.com/arnaudrco/exemples/wiki/Telemetre) VL53L0X par calcul de temps de vol a des distances de mesure maximales très différentes : 50 cm à 2 m suivant les modèles ; le banc de test affiche directement la distance sur un écran OLED

Comment connaître le code émis par cette télécommande ? un écran, un arduino et un récepteur 433 MHz suffisent ; après un test des polices de caractères ("DEADBEEF") , il imprime la valeur lue en décimal "1364" pour la touche et le protocole utilisé par la bibliothèque ( à gauche l’émetteur ; à droite le récepteur pour arduino )

<img width="722" height="532" alt="image" src="https://github.com/user-attachments/assets/ad1d2a2d-d810-4219-a8ec-357aafb8a533" />


Code [scanner](https://github.com/anumby-source/developpement-voiture/tree/main/scanner) 433MHz 

2 exemples d'utilisations des bibliothèques arduino pour commander un servomoteur ou des interrupteurs

[IRremote](https://github.com/anumby-source/developpement-voiture/tree/main/IR_servo9_IR10) est capable de lire et d'envoyer tous les signaux IR des protocoles Sharp, JVC, LG / LG2, NEC / Onkyo / Apple, Panasonic / Kaseikyo, RC5, RC6, Samsung, Sony, (Pronto), BangOlufsen, BoseWave, Lego, Whynter, FAST, MagiQuest, Velux, Universal Pulse Distance, Pulse Width.

https://docs.arduino.cc/libraries/irremote/

[RCswitch](https://github.com/anumby-source/developpement-voiture/tree/main/RCswitch) utilise tous les appareils 433/315Mhz sur Arduino, ESP8266/ESP32 ou Raspberry Pi


# outils [flipper](https://www.kickstarter.com/projects/flipper-devices/flipper-zero-tamagochi-for-hackers)

Le flipper zéro est un outil de "hacker" . Il existe de multiples outils indépendants de test pour différentes gammes RFID, IR, WIFI .. Mais ici tout est regroupé. Pour faire des doubles de télécommande, c'est pratique.  Merci à Franco pour son aide. 

<img width="778" height="429" alt="image" src="https://github.com/user-attachments/assets/21561dc5-285b-47ca-8996-97b5c631578e" />

https://boutique.ed-diamond.com/home/1668-hackable-magazine-51.html

[alternatives](https://www.zdnet.com/article/meet-hackbat-an-open-source-more-powerful-flipper-zero-alternative/)

<img width="628" height="326" alt="image" src="https://github.com/user-attachments/assets/8f8d2661-d1ac-491a-a753-4a5019820fcd" />

outil Marauder avec esp32

 Marauder est le micrologiciel qui équipe les cartes de dev qui se "pluguent" sur les broches GPIO du flipper.

<img width="337" height="448" alt="image" src="https://github.com/user-attachments/assets/de3ca3d0-eafc-458e-8082-de74a98812de" />


https://capibarazero.com/docs/esp32_s3/boards/ESP32S3
