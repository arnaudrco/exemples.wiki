8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Pour la réparation des cartes 

* Repérer les circuits intégrés 
* rechercher sur internet les schémas associés
* les schémas sont souvent très similaires 

En suivant le schéma, cela m'a aidé à réparer ; certains circuits sont simulés sous LTspice ou pour des circuits avec peu de composants, dessinez votre schéma et réalisez la simulation 

# Simulation avec Kicad

KiCAD est pratique pour faire des schémas. À partir de KiCAD v8, vous pouvez importer des schémas LTSpice dans KiCAD, ça marche plutôt bien. LTSpice est ma recommandation.

<img width="680" height="411" alt="image" src="https://github.com/user-attachments/assets/8ad81d3b-3af3-494c-ab4c-1109d69474f5" />

## dessin de schéma

Commentaire d'Etienne pour le schéma simplifié 
Pour placer les éléments : 
Tu peux faire tout le schéma en utilisant les outils de la colonne de droite.
(sinon tu peux utiliser le menu : Placer -> Tracer fil)
(ou encore la touche "w" comme wire) 

# Simulation 

La simulation de schémas électronique est étonnante de rapidité ; j'ai commencé par les exemples fournis avec le logiciel comme cet [amplificateur 100 W](https://github.com/arnaudrco/exemples/blob/main/LTSpice/100W.asc)

<img width="756" height="500" alt="Capture d’écran 2025-06-09 160642" src="https://github.com/user-attachments/assets/20c59fbb-208e-4947-9c01-e75ac1ec1e55" />


# Simulation d'une alimentation à découpage

A partir du composant ( LTxxx) 

<img width="666" height="375" alt="alimentation" src="https://github.com/user-attachments/assets/0b5bc6e3-1b80-481d-b5ed-f63fb5025c9c" />

# Simulation d'un oscillateur
Le schéma est dans les exemples "education"

<img width="460" height="386" alt="colpits2" src="https://github.com/user-attachments/assets/a5199f3c-6f1d-4cb0-aa42-ad0aab47dbf7" />

En appuyant sur simulation > run

<img width="400" height="403" alt="colpits" src="https://github.com/user-attachments/assets/48ec1603-d69a-47c0-a9d9-c6281d91be34" />


# simulation d'un détecteur de métaux

Un detecteur de métaux n'est pas facile à réaliser soi même ; voici un exemple de réalisation d'une "poêle a frire" avec un simple circuit logique très peu coûteux ; en avant pour la simulation

<img width="296" height="170" alt="image" src="https://github.com/user-attachments/assets/fe382c06-9451-40de-94c8-1ff9062d31c8" />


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

Passe bas d'ordre 1 pour ne garder que les fréquences audibles sous 20 KHz# Montage sur epoxy

![passe bas](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/passe-bas.png)

http://schema-montage-electronique.blogspot.com/2012/09/un-detecteur-de-metaux-tres-sensible.html

# Simulation sous LTSpice

Simulation sous LTSpice réalisée par Etienne du Repair Café d'Orsay

![image](https://user-images.githubusercontent.com/90700891/179235423-2dede77b-be4b-40c9-91a4-f446927ebc59.png)

# Utilisation des bibliothèques de composants

bibliothèque et [analyseur ICI](https://github.com/arnaudrco/exemples/blob/main/LTSpice/Analyseur.zip) 

Pour faire apparaître un signal dans la fenêtre de simulation, il faut:
* lancer la simulation,
* activer la fenêtre de schéma (en cliquant dans une zone vide du schéma)
* sélectionner un "net" sur le schéma (tu dois voir un symbole de type "probe", en rouge).
* Le signal correspondant doit apparaitre dans la fenêtre ".raw".
* sélectionne tous les nets que tu souhaites voir.
Et pense à sauvegarder la conf de simu:
    - activer la fenêtre de simulation (en cliquant dans une zone vide de la simulation)
    - puis file -> Save

Ci joint un exemple avec le Dview.

<img width="980" height="337" alt="image" src="https://github.com/user-attachments/assets/8c4aa1e6-0587-470a-bd61-b47423df9719" />

Note : (la fenêtre active a un cadre bleu plus foncé, la fenêtre inactive a un cadre bleu pâle)

Note 2:
Le ".inc" est générique. tu peux l'utiliser sans problème.
Pour une librairie, le ".lib" est plus précis. Mais ça marche aussi avec le ".inc".



J'utilise surtout les librairies 74HC et 74HCT que tu retrouveras ci jointes.
Comme d'habitude, les symboles (.sym) sont à placer dans la racine du projet,
et les lib dans un répertoire que tu renseigneras dans le schéma par une directive du type:
    ".lib .\Lib\74HC_v.lib"
    ".lib .\Lib\74hct.lib"

Pour le numérique, on peut améliorer la fenêtre de simulation (type analyseur logique) avec des composants de type "dview".
(= dview5, dview10, dview12) 

# Sans simulation

## [traceur de caractéristiques](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parations-incroyables#oscillo-en-mode-xy--traceur-de-caract%C3%A9ristiques) 

<img width="187" height="194" alt="image" src="https://github.com/user-attachments/assets/0bddaaec-cac2-4f9e-9b9b-8f0eea3f62c9" />

traceur de caractéristiques sans désoudage des composants

# [fiches de réparation](https://github.com/arnaudrco/exemples/wiki/Fiches-de-r%C3%A9paration)

moteur de [recherche](https://github.com/arnaudrco/visio/wiki/wiki-de-la-r%C3%A9paration#classement-des-pages-wiki) en cours
