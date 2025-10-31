8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 


# Affiche de l’atelier MJC 

l’atelier est maintenant transféré aux Muses

<img width="793" height="1058" alt="image" src="https://github.com/user-attachments/assets/4b346238-8b14-4f54-97e2-03ff59b30071" />


# Formation Atelier numérique

Voulez vous comprendre le fonctionnement des appareils électroniques qui nous entourent ? Vous initiez aux logiciels libres ? Ou simplement réaliser un montage à emporter chez vous ?
Vous pouvez être accompagnés pour réaliser un montage pour économiser l’énergie,  pour recycler des anciens jouets,  ou jouer avec des composants : des cellules photovoltaïques pour réaliser un tracker solaire , un détecteur de CO2 pour mesurer la pollution, un colorimètre pour faire un caméléon , un capteur de pression-température-humidité  pour une station météo, un détecteur à ultra-son pour une harpe musicale, ou une installation de domotique, des objets connectés, un robot, un arrosage pour un jardin partagé …
Nous proposons des ateliers numériques gratuits sous forme d’une boîte à outils pour monter des petits projets à partir de composants économiques, sans développer de code, avec l’environnement de développement « arduino » ou un simple paramétrage. En associant des bibliothèques toutes faites de composants, nous pouvons ainsi tester de multiples capteurs ou réaliser des projets ensemble

5 [niveaux](https://github.com/anumby-source/jouets/wiki) sont proposés ( électronique, arduino, wifi, robot, système )

niveau 1  : préparation de la boite à outils ; recyclage d'appareils ménagers, de jouets : garder des composants ; garder des bouts des fils électriques, récupérer des fiches, des prises USB, demander aux ateliers une plaque de circuit  "breadbord" pour réaliser des montages sans soudure

niveau 2 : les premiers automates, clique et test ; installation d'un arduino en ligne ou avec des composants

niveau 3 :  clique et connecte toi sur une connexion WIFI pour communiquer avec le monde ; les objets parlent entre eux ou avec internet

niveau 4 : les robots ; interagir avec un environnement

niveau 5 : système ; éco-système, intelligence artificielle , serveur, domotique ; le Raspberry pi avait été interdit d'importation en Australie mais c'est un outil très puissant! 

# Banc
les circuits logiques sont très anciens mais ils aident à réaliser des montages sobres ; la sobriété vaut aussi pour les composants : pourquoi prendre un calculateur surdimensionné pour accomplir une tache simple ? De simples circuits logiques nous donnent des montages efficaces et peu gourmands en ressources. De nombreux composants sont disponibles
![image](https://user-images.githubusercontent.com/90700891/190843310-d04a2658-70a3-44bf-a7e9-aa831b76ac5e.png)

Banc électronique Proto 204 : un banc de prototypage de circuits logiques 
![image](https://user-images.githubusercontent.com/90700891/180148678-8d403fd1-3820-4a81-a688-9cba00f08f16.png)

A = alim 5V
B = alim 3 à 15V
connecteurs pour A et B 
Compteur / chrono numérique
détection sonore sur HP

Base de temps fixe 1 KHz à 1 MHz 

Générateur BF variable de 1 à 100 KHz

3 monostables 0,1 ms à 1 s ( réglable x 1,2 ou 5)
Trigger à seuil ajustable
retard descente ou montée 150 micro seconde, 2 ms

12 interfaces CMOS  > TTL

3 mémoires JK entrées 
ampli BF sonore sur HP
détecteur de front
détecteur  d'impulsion

composants
12 condos 4.7 nF à 10uF
4 transistors de sortie puissance 5A (PNP et NPN)
5 potentiomètres de 100 à 1 Mohm
# Composants

CIRCUITS INTEGRES LOGIQUES CMOS
![image](https://user-images.githubusercontent.com/90700891/179907544-6ffce9e0-e99d-421b-8b97-9a7c6fbdd1b7.png)

CIRCUITS INTEGRES LOGIQUES TTL (TTL ou LS)
![image](https://user-images.githubusercontent.com/90700891/179907657-9115149a-cc0d-411e-abab-7a3b17550fde.png)
Applications
CIRCUITS INTEGRES DIVERS
![image](https://user-images.githubusercontent.com/90700891/179907868-402e1310-48a6-4dec-9570-c2a08a3cba3f.png)

CIRCUITS INTEGRES RADIO-FREQUENCE RF

![image](https://user-images.githubusercontent.com/90700891/180149405-f170231a-8c31-4ddf-9eee-5ee2b6134559.png)

DIODES
* BYW 29-200 (200 v. 8 A.) 10
* BYV 71-400 10
* ESM 765-100 (100 v. 10 A.) 7
* BY 500 (800 V – 5 A) 5
* BY ??? (1000 V – 1,5 A) 3
* SKE 1/12H1 (1, 2 KV – 1 A, diode THT) 18
* BYX 21/100 (100 V – 30 A. boitier metal) 8
* E 1100 (50 V - 30 A, boitier métal) 4
* KBS005 (pont, boitier métal à vis) 8
* Pont 50 A – 24 V (boitier métal à vis) 1

# Applications
## chargeur solaire avec un régulateur de tension

Il vous faut

* un petit panneau solaire de 5 V
* régulateur de tension ( j'ai choisi le TP4056 )
* une pile bouton rechargeable

l'ensemble revient à moins de 2 € et vous pouvez repartir avec votre montage !

Les piles boutons jetables envahissent nos appareils pour les jouets, les stations météos ou même les vélos électriques qui n'en ont pourtant pas besoin ! nous pouvons les remplacer par des batteries rechargeables. Réaliser un chargeur solaire pour batterie  en remplacement des piles boutons jetables avec un régulateur de tension TP4056 qui limite la tension de charge et une cellule solaire. Une après midi ensoleillée suffit pour recharger les 2 piles de lampe de vélo et ne plus les jeter.
![image](https://user-images.githubusercontent.com/90700891/190843474-a19d7799-1776-4636-a38f-d879db5a81be.png)
## faire de la musique avec un ne555
Amusez vous à faire un oscillateur à base du très populaire ne555 [du TP](https://www.technologuepro.com/TP-Atelier-Electronique-Pratique/TP3-4-Applications-a-base-de-circuit-NE555.pdf)

https://user-images.githubusercontent.com/90700891/182446104-b206a357-cf1d-429e-8001-e9e74753f54d.mp4

![image](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/555.png)

## compter avec des bascules logiques pour améliorer un fréquencemètre


Les diviseurs de fréquence sont faciles à fabriquer avec une bascule D. Pour prendre une image, la bascule D est un appareil photo qui enregistre la donnée D (data) en entrée. Il la recopie sur la sortie à chaque clock de l'horloge. J'inverse la sortie pour la présenter à l'entrée de la bascule. Amusez vous à faire un interrupteur "clap" qui allume puis éteint la lumière à chaque claquement de main !

![image](https://user-images.githubusercontent.com/90700891/190669067-cd851f27-3891-43d5-b34d-45bdfba67bec.png)

avec une bascule JK [référence](https://www.sonelec-musique.com/electronique_bases_diviseurs_frequence.html)

![image](https://user-images.githubusercontent.com/90700891/190669651-cd38e917-d665-4573-a528-d3ee5a83911e.png)
Poulailler
Le fil jaune en bas relie les pins 2 et 6 (D et non Q) pour réaliser un diviseur par 2 en bas et les pins 8 et 12 en haut. L'entrée est reliée au fil blanc à gauche. Un buzzer (en noir) est relié sur la sortie.

![image](https://user-images.githubusercontent.com/90700891/190683386-3994ec76-71da-464f-8db6-6f5057361987.png)

Nous avons une division par 4 avec les 2 bascules D, c'est parfait pour lire un oscillateur jusqu'a 40 MHz sur une oscilloscope limité à 10 MHz du Proto 204 [Réaliser des instruments de mesure](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures). Pour les musiciens, nous avons en divisant par 2 un décalage d'un octave et de deux octaves en divisant par 4 

Amusez vous à faire un chenillard avec les 6 bascules Data d'un 74174 ou 4 bascules Data d'un 74175. Les bascules Data enregistrent l'état logique présent sur l'entrée D lors d'un front montant de l'horloge (CK)

![image](https://user-images.githubusercontent.com/90700891/179928630-5022ba50-0093-4896-8fea-d9d02afb1ea3.png)
![image](https://user-images.githubusercontent.com/90700891/190903110-906917fe-5ef5-48e7-8dff-fd22102355c5.png)


En reliant les bascules les unes derrières les autres, voici un [registre à décalage](https://fr.wikipedia.org/wiki/Registre_%C3%A0_d%C3%A9calage)

![image](https://user-images.githubusercontent.com/90700891/180146644-911eb1b4-a4dc-40d9-81b5-0eba5721eaf1.png)

Les fils jaunes relient les sorties Q aux entrée D. Le fil vert reboucle la sortie inversée Q4 de la dernière bascule avec l'entrée D1 : au bout de 4 tops d'horloge, la sortie s'inverse. C'est un diviseur par 4 de fréquence en prenant comme état initial les 4 bascules à zéro par un reset ! 

![image](https://user-images.githubusercontent.com/90700891/190902830-0e9f458c-5a32-4836-9ec5-a31627ea6873.png)

En reliant l'entrée avec des sorties vous chiffrez vos messages !

![image](https://user-images.githubusercontent.com/90700891/180146715-17085340-7267-4194-b7f0-462d72586c42.png)

Amusez vous à faire un compteur modulo 8 avec les 3 bascules D d'un 7474. Les bascules Data enregistrent l'état logique présent sur l'entrée D lors d'un front montant de l'horloge (CK). En reliant la sortie inversée non Q de la bascule, vous obtenez une fréquence d'horloge en sortie divisée par 2, par 4 pour 2 bascules, par 8 pour 3 etc...

![image](https://user-images.githubusercontent.com/90700891/179905993-328502a1-d45d-47e8-b1d8-d33b944a6a8d.png)

# Améliorer un fréquencemètre 

Augmenter la fréquence maximale ? Les fréquencemètres sont limités ? Amusez vous à diviser par 10 la fréquence lue par un fréquencemètre avec un 7490 pour lire des plus hautes fréquences.

![image](https://user-images.githubusercontent.com/90700891/188422566-fb31af54-7b9c-4b19-9575-93b8529125a7.png)

la fréquence lue par un fréquencemètre sur la sortie C (pin8 correspondant aux états 4-5-6-7 )est divisée par 10

![image](https://user-images.githubusercontent.com/90700891/188436894-e0dfd232-adfb-474f-8ece-640c9d898aa7.png)

Voici le montage réalisé sans soudure, il ne reste qu'à alimenter le rouge (5V), le moins (0V) en bleu et les entrées/sorties respectivement en haut à gauche et à droite en jaune.

![image](https://user-images.githubusercontent.com/90700891/188459439-31510bfc-22b2-4f6c-91ca-cfe1d37cf29e.png)
Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)
Notre oscillateur est réglé sur 13 MHz, le fréquencemètre lit bien 1,3 MHz. 

![image](https://user-images.githubusercontent.com/90700891/188459622-06f2ea33-e04d-49cb-ab4f-99Poulailler6181d686f7.png)

Le circuit 74LS90 travaille à plus de 40 MHz. Pour obtenir des fréquences plus basses en sortie, nous pouvons aussi ajouter ou remplacer le 74LS90 par des diviseurs par 2 en cascade. Le 74LS90 est composé de 4 diviseurs par 2 réalisés avec des bascules 

![image](https://user-images.githubusercoAppareil a smoothie alimentation solaire pour mjc Orsayntent.com/90700891/188664591-6131d898-71f3-46b6-a068-799e0305fdd2.png)

En savoir plus sur le blog

https://www.repaircafe-orsay.org/un-nouvel-atelier-electronique-au-proto-204/

Aller plus loin pour [Réaliser des instruments de mesure](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures) et tester des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs) faire de la [micro programmation CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)

Sur Orsay, rue Ampère, à 500 mètres du Proto 204 ( Musée de la Lumière et de la Matière - Sciences ACO ), cette carte de commande pour l'ancien accélérateur contient de nombreux circuits logiques

![image](https://user-images.githubusercontent.com/90700891/190912633-337c3466-2847-4691-a106-44806f2bde50.png)

Pages connexes :

1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)

* [ Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [ Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [ Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [ Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [ Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [ Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)

1. [Ateliers](#Ateliers)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Ateliers SIOM](https://github.com/arnaudrco/exemples/wiki/Ateliers-participatifs-de-r%C3%A9paration)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [Micro-onde](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde)
* [Photovoltaique](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Apprentissage : reliure bois affûtage](https://github.com/arnaudrco/exemples/wiki/Apprentissage-manuel)
* [Logiciels-libres-PC](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Tour et PC portables](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
* [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
