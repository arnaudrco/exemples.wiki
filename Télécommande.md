8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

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

