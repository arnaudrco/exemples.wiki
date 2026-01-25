8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Les automates ont un nombre limité d'entrées/sorties. Nous avons un multitudes de capteurs disponibles pour arduino : nous avons regroupé les montages des exemples suivant les types de capteurs. Une résistance thermique va utiliser 2 fils. Certains n'utilisent qu'un seul fil de commande et deux fils d'alimentation, d'autres dialoguent avec l'automate avec 2 fils de commande ( emission / réception RX TX ) ou un protocole numérique 

# capteur infra rouge

[banc de test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper#telecommande-ir) flipper

<img width="360" height="326" alt="image" src="https://github.com/user-attachments/assets/bc08be6e-9426-4f9b-83cd-5dd6b60dbee3" />


# Altimètre

Comment avoir une altitude ? Nous pouvons utiliser un GPS ; avec un capteur de pression c'est facile : quelle est la pression atmosphérique moyenne à l'altitude de 1800 m ? La décomposition 1800 = 1500 + 300 nous amène à l'intersection de la ligne 1500 m et de la colonne 300 m où on lit la pression de 814.92 hPa (hPa = 100 Pascal). Si nous montons de 100 mètres nous perdons 10 hPa, donc 10 Pascal par mètre !

<img width="356" height="191" alt="image" src="https://github.com/user-attachments/assets/8e249d4b-ec76-48c1-a002-ab29982a74c9" />

source https://www.deleze.name/marcel/physique/TemperaturesEbullition/table_pression_atm.html

## capteurs de pression

Il existe de nombreux capteurs de pression comme le BMP280 inclus dans ATH20; avec un ancien écran Nokia 5110 et un arduino nano , je visualise la pression en Pascal

<img width="632" height="579" alt="image" src="https://github.com/user-attachments/assets/7547e3d4-e9d6-4f69-8ccd-c12328308763" />


Il faut relier arduino A4 et A7, et GND de ATH20 sur GND arduino ; c'est tout

<img width="895" height="728" alt="image" src="https://github.com/user-attachments/assets/2fe09db5-e974-4515-a5a8-c048049937ec" />

La précision est très importante : elle donne l'altitude d'un drone à moins du mètre 

<img width="667" height="673" alt="image" src="https://github.com/user-attachments/assets/cd2361e2-7e05-4d3f-9e24-a66525d54abc" />

## altimétrie

Pression suivant l’altitude ( Wikipédia )

<img width="277" height="176" alt="image" src="https://github.com/user-attachments/assets/606ab046-feff-4396-842d-6469702cb579" />


[CODE](https://github.com/arnaudrco/exemples/tree/main/board-AHT)

# [Banc-de-test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test)
# capteurs  analogiques

![affiche](https://github.com/arnaudrco/exemples/blob/main/solaire.png)

## capteurs solaires

une cellule solaire est très pratique : avec une cellule, la voiture robot de festisol va suivre une [ligne-blanche](https://github.com/anumby-source/jouets/tree/main/voiture-eclairee), en prenant deux cellules, la [voiture-festisol](https://github.com/arnaudrco/festisol/tree/main/voiture) va suivre les rayons de soleil 

# capteurs  avec un fil de commande

capteur de température et d'humidité DHT 11

![affiche](https://github.com/arnaudrco/exemples/blob/main/dht11.png)

capteur de température ds18b20 

![affiche](https://github.com/arnaudrco/exemples/blob/main/ds18b20.png)

# capteurs  avec deux fils de commande


## Accéléromètres 

ce sont des composants très répandus, économiques et efficaces 

![image](https://github.com/arnaudrco/exemples/assets/90700891/cdecb9de-b32f-4ae2-9c76-6e060dce88ae)

[utiliser un accéléromètre](https://github.com/arnaudrco/exemples/tree/main/de-accelerometre) :  les 6 DOF ( 3 degrés de liberté en position x y z + 3 angles ), 9 DOF ( avec magnétisme ), 10 DOF pour les drones avec la pression

Utilisez des quaternions pour modéliser votre capteur dans l'espace

pour les passionnés du mathématicien irlandais [Hamilton](https://github.com/anumby-source/jouets/wiki/Math#hamilton)
, voici la table de multiplication 

![image](https://user-images.githubusercontent.com/90700891/226364130-dbbf1c3c-690e-4e06-b145-64fcc2652574.png)

Amusez vous à monter un servomoteur avec votre accéléromètre

https://github.com/arnaudrco/exemples/blob/main/de-accelerometre/6050/6050.ino

## capteur de couleur pour caméléon

![image](https://github.com/arnaudrco/exemples/assets/90700891/1769d6da-3a85-4ee3-a9f7-5f278adfb92d)

Le capteur de couleurs peut être amélioré en utilisant le gamma, la couleur de température ou un algorithme de plus proche voisin pour afficher de meilleures couleurs [un caméléon avec 3 méthodes de colorimétrie](https://github.com/arnaudrco/exemples/blob/main/cameleon/read-me-cameleon.pdf) ou le très amusant arduino [caméleon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)

![image](https://github.com/arnaudrco/exemples/assets/90700891/206a3eb9-a6b9-4cf3-aae4-6bb611e187c6)

## capteur optique gestuelle

Nous pouvons aussi utiliser un ancien capteur très amusant de gestuelle adps9960

![adps9960](https://github.com/arnaudrco/exemples/blob/main/adps9960.gif)

Avec un [Affichage](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#adps9960) du capteur de couleur adps9960

## proximètre

![Source](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason/ultrason.gif)

[Source](https://github.com/anumby-source/developpement-voiture/tree/main/esp-ultrason-simple) et vidéo [Capteur](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason/ultrason.mp4) pour une [Voiture-Détection-ultrasons ](https://github.com/arnaudrco/exemples/blob/main/ultrason.mp4)

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/esp-ultrason-simple/ultrason.png)

## GPS

Il est dans les exemples de capteurs sans programmation [clique-et-connect](https://github.com/arnaudrco/exemples/blob/main/clique-et-connect/click-and-connect.pdf)

![affiche](https://github.com/anumby-source/developpement-voiture/blob/main/gps.png)

Les alimentations 0(fil bleu) et 5V(rouge) sont cachées en dessous du module esp ; les deux fils sortant de l'automate D1 et D2 sont les deux fils RX(jaune) et TX(vert) de commande du GPS

voir aussi [Banc-de-test-Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper#antenne-gps)

### comprendre les trames 

le GPS envoie des informations ; avec un ancien adaptateur pour esp01 branché sur une interface arduino ; je reçois les trames NMEA

<img width="697" height="534" alt="image" src="https://github.com/user-attachments/assets/11400c33-a036-4046-b3e6-ef3e85da6c79" />

* fil vert sur TX
* fil rouge VCC
* fil bleu GND

L'interface arduino doit être réglée sur 9600

<img width="539" height="367" alt="image" src="https://github.com/user-attachments/assets/8839299e-ec93-468d-9f87-0521e0c3c10b" />

les trames donnent chacunes un satellite

<img width="575" height="365" alt="image" src="https://github.com/user-attachments/assets/762a836c-3117-480d-98ac-7e168cd23871" />

### capteur 6M

<img width="509" height="397" alt="image" src="https://github.com/user-attachments/assets/520d5401-e8f4-4b6d-a099-be1abaa00f16" />


$GPRMC,194853.00,V,,,,,,,230126,,,N*7B
$GPVTG,,,,,,,,,N*30
$GPGGA,194853.00,,,,,0,00,99.99,,,,,,*64
$GPGSA,A,1,,,,,,,,,,,,,99.99,99.99,99.99*30
$GPGSV,1,1,03,02,,,34,08,,,33,10,,,35*70
$GPGLL,,,,,194853.00,V,N*48
après alignement

$GPRMC,195017.00,A,4842.40667,N,00212.21784,E,0.066,,230126,,,A*7F
$GPVTG,,T,,M,0.066,N,0.122,K,A*22
$GPGGA,195017.00,4842.40667,N,00212.21784,E,1,05,4.13,106.7,M,46.2,M,,*54
$GPGSA,A,3,02,27,08,10,32,,,,,,,,8.67,4.13,7.63*00
$GPGSV,3,1,09,02,77,310,37,03,14,215,23,07,,,08,08,64,163,30*45

$GPGSV,3,2,09,10,35,050,32,19,,,24,27,33,142,32,29,,,17*72
$GPGSV,3,3,09,32,33,092,32*4B
$GPGLL,4842.40667,N,00212.21784,E,195017.00,A,A*62

9 satellites sont vus [how-to-listen-to-nmea-messages](https://medium.com/@vahitdurmuss/how-to-listen-to-nmea-messages-and-convert-them-meaningful-values-in-android-1-3b5e4ad2f470)

<img width="568" height="445" alt="image" src="https://github.com/user-attachments/assets/eaa6a19e-934a-4cf6-9570-df49f2311c18" />

### capteur 8M plus récent

$GNGGA,194401.000,4842.40777,N,00212.20695,E,1,09,1.2,84.1,M,45.0,M,,*7D
$GNGLL,4842.40777,N,00212.20695,E,194401.000,A,A*4E
$GNGSA,A,3,01,02,08,10,14,27,32,,,,,,2.2,1.2,1.8,1*30
$GNGSA,A,3,22,35,,,,,,,,,,,2.2,1.2,1.8,4*38
$GPGSV,2,1,07,01,42,271,27,02,74,304,30,08,67,165,34,10,37,051,31,0*6D

$GPGSV,2,2,07,14,21,314,27,27,36,142,26,32,31,096,37,0*5C
$BDGSV,1,1,03,22,54,110,30,34,,,30,35,23,109,19,0*76
$GNRMC,194401.000,A,4842.40777,N,00212.20695,E,0.00,357.42,230126,,,A,V*00
$GNVTG,357.42,T,,M,0.00,N,0.00,K,A*24
$GNZDA,194401.000,23,01,2026,00,00*47

$GPTXT,01,01,01,ANTENNA OK*35
11 satellites !


## WebCam

Une webcam est utilisée dans le projet en cours  [developpement-voiture](https://github.com/anumby-source/developpement-voiture) est sur le site anumby 

![affiche](https://github.com/arnaudrco/exemples/blob/main/webcam.png)

La webcam se connecte sur l'[électronique-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)

## capteur  de champ magnétique

Le code pour utiliser un HCM5883 avec un afficheur NOKIA de récupération est [ici](https://github.com/arnaudrco/exemples/blob/main/clique-et-test/board5110-compas)

![affiche](https://github.com/arnaudrco/exemples/blob/main/clique-et-test/board5110-compas/test.png)

## tester chaque capteur avec un afficheur 

Amusez vous a assembler des capteurs et un afficheur pour comprendre leur fonctionnement !

![affiche](https://github.com/arnaudrco/exemples/blob/main/clique-et-test/test-detecteur.png)

https://github.com/arnaudrco/exemples/tree/main/clique-et-test

https://github.com/anumby-source/jouets/wiki
* [CO2](https://github.com/arnaudrco/exemples/wiki/Mesure-CO2)
* [Math](https://github.com/anumby-source/jouets/wiki/Math)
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


[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
