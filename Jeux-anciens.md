8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

1. [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
1. [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Jouets à construire](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
1. [Jouets à construire pour tout petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

Réparation de jeux anciens

# Jeux sous CD ROM

![image](https://user-images.githubusercontent.com/90700891/223075015-c3aa7da3-9e95-468e-bd7a-996971e7cabf.png)


Les anciens jeux PC sous des anciennes versions de windows ne fonctionnent plus ? comment faire tourner les jeux comme Tim Tom et Zoé sur Linux ou Windows ?

## avec un PC sous Linux

le logiciel wine est gratuit, il s'installe à partir de la logithèque

![image](https://user-images.githubusercontent.com/90700891/223090782-33781681-0cf8-485c-9641-bf35bb8a594d.png)

Je recommande le site https://wine.htmlvalidator.com/install-wine-on-linux-mint-20.html pour la dernière version

l'installation est assez longue mais elle réussit même à ajouter les utilitaires .NET

     sudo apt install --install-recommends winehq-stable

## avec un PC sous windows 

j'ai commencé à regarder les modes de compatibilité

![image](https://user-images.githubusercontent.com/90700891/223085605-1f48e0ff-ad0d-4ff1-99b2-8c82b4c78b91.png)


# Kits arduino

Avec l'immense bibliothèque de jeux sous [arduino](https://github.com/arnaudrco/exemples/tree/main/ateliers-arduino) , amusez vous à ajouter des cartes (shield) avec des joysticks, des leds, un buzzer 

![diy](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/kit-bouclier.png)

Pour afficher des segments le code est [ici](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/Led_Display/Led_Display.ino)

![diy](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/Led_Display/dyi-multi.png)

Pour le shield joystick, la bibliothèque est [ici](https://github.com/arnaudrco/exemples/tree/main/DIY-gamer/shield-joystick)

Amusez vous à ajouter des  [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

![diy](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/kit-servo.png)

Un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs) avec un arduino pour faire plein de jouets nouveaux comme une télécommande de bateau 

![diy](https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo/bateau.png)

https://github.com/arnaudrco/exemples/blob/main/tft-bateau-servo

# Kit DIY-gamer

Le kit DIY-gamer de TWSU fonctionne avec un arduino uno

![diy](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/diy.png)

8 ans, c'est une éternité en informatique ! Les liens sont brisés sur le site du constucteur coréen ; la librairie Gamer est à enregistrer lors de la première compilation ; amusez vous à jouer avec les chaines de caractères (printString), la cellule sensible à la lumière, le capteur IR de télécommande, les LEDs etc.

[Enregistrer Gamer dans Outils>gérer les bibliothèques  ](https://github.com/techwillsaveus/Gamer)

Paint : dessin d'un motif 8x8 pixels [code ici](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/paint/paint.ino)

start pour enregistrer ou effacer un pixel

déplacement avec les flèches de direction

Voici plein d'idées de montages 

https://github.com/techwillsaveus/Gamer/tree/master/examples

https://github.com/rikcross/TWSU

https://github.com/mattbrailsford/DiyGamer

Pour les cartes esp, enregistrer sous le gestionnaire de carte  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

# Edison

![image](https://github.com/arnaudrco/exemples/assets/90700891/3c549147-8409-4121-a15a-88d112e164fd)

Récupération d'anciens robots sans mode d'emploi : il faut charger un programme en imprimant un code barre ou aussi en scratch et en python en chargeant par le biais du port audio sur le site de l'éditeur https://meetedison.com/edcreate/

voici le fichier pour imprimer des codes barres [ici](https://github.com/arnaudrco/exemples/blob/main/DIY-gamer/Edison-robot-barcodes.pdf)

Pour aller plus projet de [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)