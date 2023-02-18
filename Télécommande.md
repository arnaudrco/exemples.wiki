
Sommaire:
1. [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
1. [Télécommandes IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Exemples](#Exemples)

Comment réaliser facilement des télécommandes ou des télémesures ?

# par liaison radio

avec un afficheur dédié arduino, nous dessinons un [écran](https://github.com/arnaudrco/exemples/tree/main/tft-bateau-servo) avec 5 pavés directionnels : en appuyant sur un pavé, il apparaît en bas de l'écran et la commande est envoyée 

![affiche](https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo/ecran.png)



Pensez à installer la librairie "RCSwitch" : elle peut aussi servir pour tout un ensemble de matériels comme des prises télécommandées : elle est très bien faite. Voici une vue de l'intérieur du boitier arduino : l'emetteur est branché sur le connecteur en bas (ISCP)

![affiche](https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo/bateau.png)

nous utilisons des emetteurs ou des récepteurs radio pour réaliser un [scanner-radio-433MHz](https://github.com/arnaudrco/exemples/tree/main/scanner-radio-433MHz) : le protocole de communication de la télécommande et le code sont alors affichés de cette commande de porte de garage ou de coffre de voiture (en bas à droite)

![affiche](https://github.com/arnaudrco/exemples/blob/main/scanner-radio-433MHz/scanner.png)

# par infrarouge

Nous pouvons faire de même avec une diode infrarouge. Le code d'une télécommande peut être décodé puis renvoyé avec un arduino emetteur qui sert de télécommande, ou un arduino recepteur pour [actionner-un-servomoteur](https://github.com/arnaudrco/exemples/tree/main/Telecommande-IR-servomoteur)

![affiche](https://github.com/arnaudrco/exemples/blob/main/Telecommande-IR-servomoteur/ir.png)

Pensez à installer la librairie "IRremote" : très utile pour recycler une vieille télécommande d'appareil électronique et commander le déplacement d'un servomoteur en relevant soigneusement les codes émis pour les enregistrer dans votre code

voir une réalisation sur https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR

# par wifi

plein de télécommandes amusantes par wifi pour réaliser des  [jouets](https://github.com/anumby-source/jouets/wiki) ou de la [domotique](https://github.com/arnaudrco/exemples/blob/main/read-me-domotique.pdf)

