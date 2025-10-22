8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# Générateur de signaux

Pour préparer un stand mesure pour les [éco délégués](https://github.com/arnaudrco/festisol/wiki/Ecod%C3%A9l%C3%A9gu%C3%A9s), j'avais besoin de 2 oscillateurs identiques ; en utilisant des fréquences multiples, cela donne de très beaux sons !

<img width="902" height="605" alt="image" src="https://github.com/user-attachments/assets/c9fa7e7c-534c-4daf-aede-1426fabe9be8" />


# Alimentation réglable

<img width="1051" height="580" alt="image" src="https://github.com/user-attachments/assets/0d411139-2c02-41c4-9343-45cb7e943d51" />

Il me manquait une petite alimentation réglable ; jai imprimé un boitier ; elle donne de 5V à 20 V avec une simple prise USB, un convertisseur MT3608 

<img width="177" height="177" alt="image" src="https://github.com/user-attachments/assets/cdb6b645-30dc-42e6-9ffc-155dc2710262" />

Le boitier était tout fait Boitier pour convertisseur de tension XL4005 ; j'ai juste changé la hauteur avec [openscad](https://github.com/arnaudrco/exemples/wiki/Impression-3D-Openscad)

<img width="440" height="307" alt="image" src="https://github.com/user-attachments/assets/ab748d12-692c-410c-bf95-e432e3eee4c1" />

Lire [stockage-d'énergie](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)

# analyseur de son

avec un esp je réalise une transformée de Fourier (FFT )

https://github.com/arnaudrco/exemples/assets/90700891/88db3d8a-757e-49c8-8d94-aab9dafae7b9

code [ici](https://github.com/G6EJD/ESP32-8266-Audio-Spectrum-Display/tree/master)


# un oscillo pour Gometz

Un instrument de mesure du commerce pour le nouveau repair café de [Gometz](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL). J'ai aussi refait mon propre [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)

![image](https://github.com/arnaudrco/exemples/assets/90700891/c49388d7-ad09-40ca-b89e-2e3d6265a311)

# Sans soudure

Les [Montages](https://github.com/anumby-source/jouets/wiki/Montages) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

![image](https://github.com/arnaudrco/exemples/assets/90700891/4f04b61a-bf75-431d-b73f-8df2e165b976)

Générateurs et mesures de toutes sortes : les instruments de mesure professionnels sont souvent volumineux et peu accessibles. Amusez vous a construire vos propres instruments ! Il existe des kits ou des modules de type arduino très économiques. En associant ces éléments équipez vous facilement ou monter un projet pour chasser les trésors

## gravitation

Les capteurs sont dans [Accéléromètres](https://github.com/arnaudrco/exemples/wiki/Capteurs#acc%C3%A9l%C3%A9rom%C3%A8tres). 

![image](https://github.com/arnaudrco/exemples/assets/90700891/f5f1b446-0fe4-4f24-9540-874dfe9282d5)

Code [ici](https://github.com/anumby-source/jouets/tree/main/board_5110_5883)

Ils donnent l'accélération sur les 3 axes de rotation et les 3 ordonnées soient 6 degrés de liberte

![image](https://github.com/arnaudrco/exemples/assets/90700891/935cbdff-b81b-4cb1-a921-bc809ae83ba8)

Pour la modélisation j'utilise les quaternions 

Photo prise sur le pont de Broom à Dublin [source](https://fr.m.wikipedia.org/wiki/Quaternion#)

![image](https://github.com/arnaudrco/exemples/assets/90700891/f00f4efc-5550-4148-9ff2-a5281f8d6b00)

Comme les nombres imaginaires pour le plan, les matrices i j k  donne une représentation de l'espace

![image](https://github.com/arnaudrco/exemples/assets/90700891/df0ae50c-d28a-4a8c-b14b-fd5764482e2e)

C'est magique : avec les nombres complexes nous traitons tous les vecteurs dans un plan, avec les quaternions nous allons jouer avec les 3 dimensions pour réaliser une centrale inertielle. En intégrant l'accélération, elle me donne les vitesses. En intégrant les vitesses, j'ai le déplacement dans l'espace. 

## champ magnétique

Ils donnent le champ magnétique sur les 3 axes soient 3 degrés de liberté. En prenant un petit  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) de Nokia recyclé, sans aucune soudure sur une planche de contact, j'ai réalisé un appareil de mesure 

Code [ici](https://github.com/anumby-source/jouets/blob/main/board_5883_champ_magnetique/board_5883_champ_magnetique.ino)

![image](https://github.com/arnaudrco/exemples/assets/90700891/335a00ae-1d27-4bde-a7a0-fa2ce6a9a014)

Le capteur de champ de gravité n'est pas précis et dérive sur le plan horizontal : il n'a pas de possibilité de se recaler automatiquement. Il est associé à une boussole magnétique soient 9 degrés de liberté

## pression

Le capteur de pression est très précis pour fournir l'altitude.

![image](https://github.com/arnaudrco/exemples/assets/90700891/d8f93372-7b04-48c1-ae04-975d7baae083)

Code [ici](https://github.com/anumby-source/jouets/tree/main/board_5110_bmp180)

Associé au champ magnétique et l'accélération soient 10 degrés de liberté il équipe les drones ou les avions ! Nous avons une centrale inertielle miniaturisée 

![image](https://github.com/arnaudrco/exemples/assets/90700891/4745aad3-e392-45cc-b52e-f8403b14882d)

Notre centrale inertielle est très sensible aux erreurs de mesure. En intégrant l'accélération deux fois, les erreurs sont amplifiées. Un recalage est possible à l'arrêt ; avec un couplage faible entre les 3 capteurs et en utilisant la gravité, le champ magnétique terrestre et la variation de pression suivant l'altitude nos mesures deviennent meilleures

![image](https://github.com/arnaudrco/exemples/assets/90700891/9a892543-4d79-4ca7-97cb-4550b75da88b)

Code [ici](https://github.com/anumby-source/jouets/tree/main/board_5110_9250)

# Montage sur epoxy

## décalage de fréquence

Un capteur de champ magnétique existe tout intégré dans la rubrique sur les capteurs [ici](https://github.com/arnaudrco/exemples/wiki/Capteurs). Mais je peux le faire aussi avec un simple circuit logique. Touche pas à ma canette ? Amusez vous à réaliser avec du matériel de récupération un détecteur de canettes métalliques  pour faire une poêle à dépolluer. Il faut une boite en carton, du fil de téléphone, une self ajustable et quelques composants récupérés sur un vieux poste de radio à transistors. Le détecteur émet un son plus ou moins aigu en fonction des objets métalliques qui passent devant lui.

https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/READ-ME-COLPITTS.md

Le prototype est réalisé avec un écouteur pour recevoir le battement de fréquence. Le fil électrique est enroulé autour d'une boite en carton. Lorsqu'un objet métallique est à proximité de la boîte, la fréquence varie fortement dans l'écouteur.

![image](https://user-images.githubusercontent.com/90700891/190603073-c7922720-ba8d-4f22-a4fa-2f46684bafdb.png)


Nous utilisons un circuit économique CD4011 composé de 4 portes logiques "et" suivies de "non" logique. Pour réaliser un socialisateur n'importe quel circuit logique inverseur suffit. 

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/4011-logique.png)

Une sortie sur haut parleur ou des écouteurs est disponible mais ça siffle dans les oreilles. Schéma électrique version piézoélectrique  (à brancher sur la sortie à droite) 

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/4011.png)

Le montage électrique sur une plaquette époxy

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/champ.png)

Le montage utilise 2 oscillateurs Colpitts branchés sur une porte logique NAND d'un circuit intégré très économique CD4011

![colpitts](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/colpitts.png)
L

https://user-images.githubusercontent.com/90700891/178440713-50278df6-b641-4403-97e2-cd89286fb585.mp4

Le montage utilise 2 oscillateurs Colpitts branchés sur une porte logique NAND du circuit intégré CD4011

capacités suivant la self : 2 x 2 nF pour une fréquence de 200 KHz

capacités suivant le nombre de tours de fil téléphone : 2 x 22 nF pour 3 m de fil
 
Pour le filtre passe bas :résistance de 15 Kohms avec une capacité de 22 nF

La porte NAND prend en entrée les 2 oscillateurs et fournit un signal dont la valeur moyenne est de 3/4 du voltage du 4011

résistance ajoutée de 47 Kohms vers la masse 

Calcul du colpitts :

![colpitts](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/colpitss-calcul.png)

Passe bas d'ordre 1 pour ne garder que les fréquences audibles sous 20 KHz

![passe bas](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/passe-bas.png)

http://schema-montage-electronique.blogspot.com/2012/09/un-detecteur-de-metaux-tres-sensible.html

Simulation sous LTSpice réalisée par Etienne du Repair Café d'Orsay

![image](https://user-images.githubusercontent.com/90700891/179235423-2dede77b-be4b-40c9-91a4-f446927ebc59.png)

# Réalisation d'un inductancemètre

Il est facile de mesurer une fréquence. Un appareil spécifique existe pour mesurer des inductances. Amusez vous à construire un inductancemètre avec un circuit 74LS00, 2 capacités de 150 pF et un bout de barreau de ferrite récupéré sur un vieux poste de radio

![image](https://user-images.githubusercontent.com/90700891/183016660-ece7ec2c-8a40-4c21-bfc2-32ef0df9db37.png)

Nous avons un oscillateur avec deux capacités C1 et C2 identiques et une des 4 portes logiques. Nous utilisons une porte logique des 3 restantes pour avoir un signal plus carré pour les hautes fréquences. 

![image](https://user-images.githubusercontent.com/90700891/183243627-4bae078f-1d58-4213-b4bd-3c1cc6c9324a.png)

Le 74LS00 est identique au CD4011 pour le brochage. N'importe quel circuit logique récupéré sur une ancienne plaque électronique avec un inverseur peut convenir s'il accepte de travailler à haute fréquence pour des petites inductances . Les séries 74HC00 plus récentes fonctionnent très bien aussi !

![image](https://user-images.githubusercontent.com/90700891/183243314-e4417f76-171d-4c9a-9297-5e203353a2d0.png)

Le montage a été fait un soudant les fils à l’arrière de la plaque de bakélite

![image](https://user-images.githubusercontent.com/90700891/183016831-47a7b8bf-74bd-407f-b83e-0a8bd39b46a0.png)

La fréquence est lue par un oscilloscope ici et varie de 13 à 33 MHz suivant la position du barreau de ferrite 

![image](https://user-images.githubusercontent.com/90700891/183016317-8eef02a3-aba4-4e5a-8135-2098673903ac.png)

La fréquence 13 MHz est lue par un fréquencemètre du commerce

![image](https://user-images.githubusercontent.com/90700891/189313416-6d2758da-7db8-49b5-bc12-de54d2a5cb52.png)


Avec une [Calculatrice pour Oscillateur Colpitts ](https://www.calculatoratoz.com/fr/colpitts-oscillator-Calculators/CalcList-2379) nous avons la fréquence et la capacité de notre schéma

![image](https://user-images.githubusercontent.com/90700891/183020242-168ba521-9e98-424b-9f36-fc384d3693fe.png)

Avec un navigateur, nous avons directement l'inductance L en mH (milliHenri) en rentrant la fréquence F en MHz sur un navigateur ou une calculatrice la formule = 0.34 / (33)² si 33 MHz est la fréquence F observée sur l'oscilloscope

![image](https://user-images.githubusercontent.com/90700891/183591053-3a0d5253-675e-478e-835f-f7d8cc169945.png)

Nous avons essayé au Proto 204 l'oscillateur, l'oscilloscope monte jusqu'à 10 MHz 

![image](https://user-images.githubusercontent.com/90700891/190182932-2cfe7427-42c9-4e9d-928b-1ab15931dcdb.png)

Amusez vous dans [wiki Proto-204](https://github.com/arnaudrco/exemples/wiki/Proto-204) à [Améliorer un fréquencemètre](https://github.com/arnaudrco/exemples/wiki/Proto-204#am%C3%A9liorer-un-fr%C3%A9quencem%C3%A8tre)

## décalage de phase

Touche pas à ma canette ? Le détecteur émet un son plus ou moins fort en fonction des objets métalliques qui passent devant lui. Amusez vous à mesurer un décalage de phase entre 2 bobines en ajustant le potentiomètre VR1 ( métaux ferreux ou non ferreux )

![image](https://user-images.githubusercontent.com/90700891/194060831-5c608e34-9319-45b3-9ec1-cfceac541a0d.png)

Ce montage ancien amplifie de signal à la sortie VR2 (PEAK) 

![image](https://user-images.githubusercontent.com/90700891/194061749-4b00dc9f-c5b0-42bc-b862-ac9f2a1165ba.png)


# fréquences 

[avec un seul potentiometre, nous allons créer un générateur de fréquences : la position du potentiometre enregistre la gamme de fréquence  en appuyant sur la touche reset](https://github.com/arnaudrco/exemples/tree/main/AD9833-potentiometre-scan)

0 : f= 100 x valeur du potentiometre

1 : f= 1000 

2 : f= 10000 

3 : f= 100000 L

![affiche](https://github.com/arnaudrco/exemples/blob/main/AD9833-potentiometre-scan/ad9833.png)

[avec un fréquencemetre, je peux augmenter la fréquence maximale. Les fréquencemètres sont limités ? Amusez vous à   lire des plus hautes fréquences ](https://github.com/arnaudrco/exemples/wiki/Proto-204#am%C3%A9liorer-un-fr%C3%A9quencem%C3%A8tre)

# signaux de toutes sortes

Un générateur de signaux est utile pour réparer un circuit. Les rapports entre les fréquences sont amusants à observer, ainsi que le rapport cyclique

![affiche](https://github.com/arnaudrco/exemples/blob/main/onde.png)

# courant

une alimentation de PC de récupération et voici notre générateur de tension prêt 

![affiche](https://github.com/arnaudrco/exemples/blob/main/alimentation.png)

# Moyens de contrôle des Muses et du Proto

Projet en cours [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)

## oscillo de récupération

[Etienne/Sylvain] étudier réparation de l’oscilloscope qui est au local

## oscillo de voyage

Pour emporter dans un sac à dos

![image](https://github.com/arnaudrco/exemples/assets/90700891/6e115b0b-3877-428c-bf8c-905c92d3cb1a)

## oscillo fixe pour les Muses

modèle avec générateur incorporé 2x100 MHz

![image](https://github.com/arnaudrco/exemples/assets/90700891/36bc73eb-4cca-4e64-8d59-c401c0e8fff5)

# Qualité de l'air

détecteur de CO2 et de pollution [qaby](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D#qaby)



# Références

Articles scientifiques
• 1Internal Temperatures in a Honey Bee Hive, Millers Homestead LLC, 2016.
Consultable sur
http://www.millershomestead.com/NCBroodHeatingCooling.pdf
• 2Monitoring of swarming sounds in bee hives for early detection of the
swarming period, divers auteurs, 2008. Consultable sur
https://www.researchgate.net/publication/229224190_Monitoring_of_swarm
ing_sounds_in_bee_hives_for_early_detection_of_the_swarming_period
• 3A Smart Sensor-Based Measurement System for Advanced Bee Hive
Monitoring, divers auteurs - Università Politecnica delle Marche, 2020.
Consultable sur
https://www.researchgate.net/publication/341304426_A_Smart_Sensor-
Based_Measurement_System_for_Advanced_Bee_Hive_Monitoring
• 4On the Importance of the Sound Emitted by Honey Bee Hives, divers auteurs
- Università Politecnica delle Marche, 2020. Consultable sur
https://www.researchgate.net/publication/346499008_On_the_Importance_of
_the_Sound_Emitted_by_Honey_Bee_Hives


Pages connexes
1. [Math](https://github.com/arnaudrco/exemples/wiki/Mesure-CO2)
1. [Générateur-de-signaux](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateur-de-signaux)
1. [Convertisseur-de-tension-:-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
1. [Math](https://github.com/anumby-source/jouets/wiki/Math)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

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