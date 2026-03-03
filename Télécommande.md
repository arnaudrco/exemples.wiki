8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# Récepteur toute télécommande

<img width="664" height="557" alt="image" src="https://github.com/user-attachments/assets/ceceec6c-7755-4ac2-940f-7d7f6c9b6c6a" />

lorsque j'appuye sur un bouton d'une télécommande, le module me donne le code de la télécommande

<img width="275" height="83" alt="image" src="https://github.com/user-attachments/assets/44f42741-4ad4-4945-a5ad-be04308eda00" />

- VCC -> 3.3V
- GND -> GND
- MOSI -> GPIO13 (D7)
- MISO -> GPIO12 (D6)
- SCK -> GPIO14 (D5)
- CSN -> GPIO15 (D8)
- GDO0 -> GPIO5 (D1)

[CODE](https://github.com/arnaudrco/exemples/tree/main/cc1101)

# essai de transmission

<img width="619" height="232" alt="image" src="https://github.com/user-attachments/assets/0eec6ff5-81ab-4c19-8c56-0fbd40c3558a" />


<img width="412" height="318" alt="image" src="https://github.com/user-attachments/assets/68ac9911-15cb-47ca-947d-2bd1e79cb40c" />


Schéma du CC1101

<img width="553" height="364" alt="image" src="https://github.com/user-attachments/assets/5a21c51b-222c-4dc6-87f5-ca3c5cfbea81" />

## montage sur esp

<img width="383" height="622" alt="image" src="https://github.com/user-attachments/assets/ed59fe32-e96f-4ba7-9a85-44c2cb3a6525" />

pas très pratique ; la bibliothèque n'indique pas le brochage pour la transmission (SPI) ; la broche de sélection est libre

* D5 SCL fil vert (imposé)
* D6 MISO fil blanc
* D7 MOSI fil jaune (imposé)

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

Comment réaliser facilement des télécommandes ou des télémesures ? Un jouet n'a plus de télécommande ? Fabriquez une nouvelle télécommande avec peu de matériel [ici](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-Grave-Digger)

![image](https://github.com/arnaudrco/exemples/assets/90700891/0cfe6aad-5167-4da5-9055-d276adfc37be)

# télécommande de garage

<img width="600" height="196" alt="image" src="https://github.com/user-attachments/assets/b575befd-fe5b-408d-9304-ff7459102488" />

broches CC1101

<img width="649" height="332" alt="image" src="https://github.com/user-attachments/assets/f684f7f8-4bf9-4d3c-a8a8-53bd1c73cccc" />

broche esp

<img width="433" height="292" alt="image" src="https://github.com/user-attachments/assets/e4349779-17bc-4d69-8bf9-6d216a6e00a9" />


https://www.hackster.io/abouhatab/replacing-raspberry-pi-zero-w-gate-opener-with-xiao-rp2040-9ecd4a

# par wifi [esp now](https://github.com/anumby-source/developpement-voiture/wiki/T%C3%A9l%C3%A9commande-esp%E2%80%90now) 


# par liaison radio

avec un afficheur dédié arduino, nous dessinons un [écran](https://github.com/arnaudrco/exemples/tree/main/tft-bateau-servo) avec 5 pavés directionnels : en appuyant sur un pavé, il apparaît en bas de l'écran et la commande est envoyée 

![affiche](https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo/ecran.png)

Pensez à installer la librairie "RCSwitch" : elle peut aussi servir pour tout un ensemble de matériels comme des prises télécommandées : elle est très bien faite. Voici une vue de l'intérieur du boitier arduino : l'emetteur est branché sur le connecteur en bas (ISCP)

![affiche](https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo/bateau.png)

nous utilisons des émetteurs ou des récepteurs radio pour réaliser un [scanner-radio-433MHz](https://github.com/arnaudrco/exemples/tree/main/scanner-radio-433MHz) : le protocole de communication de la télécommande et le code sont alors affichés de cette commande de porte de garage ou de coffre de voiture (en bas à droite)

![affiche](https://github.com/arnaudrco/exemples/blob/main/scanner-radio-433MHz/scanner.png)

# par infrarouge

Nous pouvons faire de même avec une diode infrarouge. Le code d'une télécommande peut être décodé puis renvoyé avec un arduino emetteur qui sert de télécommande, ou un arduino recepteur pour [actionner-un-servomoteur](https://github.com/arnaudrco/exemples/tree/main/Telecommande-IR-servomoteur)

![affiche](https://github.com/arnaudrco/exemples/blob/main/Telecommande-IR-servomoteur/ir.png)

Pensez à installer la librairie "IRremote" : très utile pour recycler une vieille télécommande d'appareil électronique et commander le déplacement d'un servomoteur en relevant soigneusement les codes émis pour les enregistrer dans votre code

voir une réalisation sur https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR

# par wifi

plein de télécommandes amusantes par wifi pour réaliser des  [jouets](https://github.com/anumby-source/jouets/wiki) ou de la [domotique](https://github.com/arnaudrco/exemples/blob/main/read-me-domotique.pdf)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)

# Autres projets


[télécommande vocale](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)

[télécommande IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)

[radio esp](https://github.com/anumby-source/developpement-voiture/wiki/T%C3%A9l%C3%A9commande-esp%E2%80%90now)

[principe](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)

1. [Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
1. [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Jouets à construire](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
1. [Jouets à construire pour tout petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

