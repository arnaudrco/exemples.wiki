8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication  [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki)micro-python [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog ateliers numériques 

Le site ENEDIS n'est pas toujours opérationnel ; c'est pratique d'avoir des outils de mesure indépendants d'internet

![image](https://github.com/arnaudrco/exemples/assets/90700891/1488fa91-9a9e-4f36-a8ee-a52c81db1a15)

Avec le module PZEM ou des prises de mesure de consommation, j'ai l'information

![pzem](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-pzem.png)

amusez-vous à construire ce module de lecture de la consommation électrique avec une plaque de circuit. 

Vous enregistrez tasmota dans un simple esp en appuyant sur la touche "connect" ! Il faut un navigateur compatible avec "web browser" comme chromium. Brancher un esp sur prise USB et en même temps naviguer sur l'adresse 

https://tasmota.github.io/install/ 

![04](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-04.png)

Des câbles et un connecteur suffisent pour se brancher sur la plaque

![connecteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-connecteur.png)

l’emplacement des entrées/sorties est enregistrée dans les paramètres

![connecteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-parametre.png)

vous avez même une console 

![console](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-console.png)

Vous pouvez même automatiser la configuration de votre module en recopiant le texte 

{“NAME”:“PZEM-004”,“GPIO”:[255,255,255,255,98,62,255,255,255,255,255,255,255],“FLAG”:15,“BASE”:18}

Et si j'ai plusieurs modules PZEM ? Tasmota ne gère qu'un module : amusez vous à créer plusieurs PZEM

https://github.com/xlyric/multi-Pzem-esp8266-domoticz

ou l'écrire vous même à partir d'un arduino et la bibliothèque https://codeload.github.com/olehs/PZEM004T/zip/master

amusez vous à [relever-ma-comsommation-LINKY-avec-un-simple-esp](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)