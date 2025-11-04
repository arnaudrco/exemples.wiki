8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

<img width="275" height="183" alt="image" src="https://github.com/user-attachments/assets/973da091-83a9-467e-8703-cb7f40e98c2a" />

# Simulation avec MatLab

source [mathworks](https://fr.mathworks.com/discovery/drone-simulation.html?s_tid=srchtitle_site_search_1_drone)

<img width="806" height="219" alt="image" src="https://github.com/user-attachments/assets/fa097e4c-0fc7-4e9b-8fa8-3e7083d899ba" />


La simulation constitue une étape importante dans le développement des drones. [MATLAB®](https://fr.mathworks.com/products/matlab.html) et [UAV Toolbox](https://fr.mathworks.com/help/uav/index.html) supportent la simulation drone et vous permettent de :

*     Comprendre la dynamique des drones et réaliser des études de compromis avant la création de prototypes
*     [Régler les paramètres et les modèles](https://fr.mathworks.com/help/uav/ug/tuning-waypoint-follower-for-fixed-wing.html) avant leur chargement dans le drone
*     Tester la robustesse des modèles et des algorithmes dans des conditions limites sans compromettre le drone
*     Créer un [environnement virtuel](https://fr.mathworks.com/help/uav/ug/uav-scenario-tutorial.html) adapté aux cas de test
*     Exécuter rapidement plusieurs scénarios et cas de test

En règle générale, la création d'une [simulation drone](https://fr.mathworks.com/help/uav/scenario-simulation.html?s_tid=CRUX_lftnav) inclut les composants suivants, qui peuvent être développés dans MATLAB® et [Simulink®](https://fr.mathworks.com/products/simulink.html) :

*     [Le modèle dynamique du drone](https://fr.mathworks.com/help/uav/ref/guidancemodel.html) (modèle physique) composé des équations du mouvement du drone
*     [Le modèle de contrôle de vol du drone](https://fr.mathworks.com/help/uav/guidance-navigation-and-control.html) pour modéliser la logique de contrôle du drone
*     [Les modèles de capteurs](https://fr.mathworks.com/help/uav/ug/choose-a-sensor-for-3d-simulation.html) pour simuler les capteurs du drone comme le [GPS](https://fr.mathworks.com/help/uav/ref/gpssensor-system-object.html) et l'[INS](https://fr.mathworks.com/help/uav/ref/inssensor-system-object.html)
*     Les algorithmes autonomes pour [percevoir l'environnement et identifier les obstacles](https://fr.mathworks.com/help/uav/ug/depth-and-semantic-visual-with-ue4.html)
*     L'environnement de simulation, comme [Cuboid World](https://fr.mathworks.com/help/uav/ref/uavscenario.html) et [Unreal Engine®](https://fr.mathworks.com/help/uav/ug/3d-simulation-for-unmanned-aerial-vehicles.html), qui sont des environnements virtuels créés pour tester les algorithmes et visualiser le comportement du vol


# Maquette esp drone

[télécommande esp-now](https://github.com/anumby-source/developpement-voiture/wiki/T%C3%A9l%C3%A9commande-esp%E2%80%90now)

merci Gilles pour les développements en Python ! 

https://github.com/gildeb/Drone-Anumby

## Assemblage et désassemblage du programme esp-drone

<img width="441" height="314" alt="image" src="https://github.com/user-attachments/assets/2637be8d-87c7-44fe-bea5-c38170633e04" />

* flèche bleue : Nous montons des briques du logiciel réécrites en Python

* Le drone a une trop faible autonomie ; le seuil de la batterie enclenchant l'arret du drone est trop haute ; nous avons modifié le logiciel grâce à nos briques  

## Conception et réalisation d'un drone quadrirotor comprenant:

     la fabrication du chassis
     la réalisation d'une carte de contrôle de vol
     la programmation du contrôleur (en micropython ou C) avec stabilisation d'attitude et d'altitude

Dans un premier temps, afin de se familiariser avec le code du contrôleur, on utilise un esp-drone :

https://docs.espressif.com/projects/espressif-esp-drone/en/latest/gettingstarted.html

associé au projet open-source:

https://github.com/espressif/esp-drone

https://github.com/gildeb/Drone-Anumby

## développement en [python](https://github.com/gildeb/Drone-Anumby/tree/main/Micropython)

L'interface Thonny est très simple 

<img width="301" height="327" alt="image" src="https://github.com/user-attachments/assets/3d3b25c7-5f95-47bb-a16e-cba35d373ab6" />

Le drone esp est livré avec un environnement [crazyflie](https://github.com/espressif/esp-drone/tree/master/components/core/crazyflie) très complexe. Nous repartons de zéro avec la construction des briques élémentaires :  reprise de notre projet jeunesse ( "esp now" ) refonte d'une télécommande :

<img width="373" height="293" alt="image" src="https://github.com/user-attachments/assets/deab0b66-2b8b-435c-aa52-c0caba1d4580" />

contrôle des moteurs, , et une boucle d'asservissement avec le gyro... 

    test_ADC_bat.py : affiche en continu (toutes les secondes), le voltage de la batterie (penser à connecter la batterie, CTRL-c pour interrompre))
    test_motors.py : fait tourner les moteurs les uns à la suite des autres pendant un seconde (penser à connecter la batterie et vérifier le sens de rotation des 4 hélices)
    test_MPU6050.py : initialise l'IMU et affiche en continu (3 fois par seconde) le pitch (tangage) et le roll (roulis) en degrés (CTRL-c pour interrompre)

## matériel

### protection des hélices

La maquette commerciale est fragile ; la protection des hélices a été renforcée avec une barrière réalisée en 3D 

<img width="480" height="476" alt="image" src="https://github.com/user-attachments/assets/98a48d25-8988-43e1-899b-659a069fa11b" />

Fichier [STL](https://github.com/gildeb/Drone-Anumby/blob/main/Hardware/protection%20helices.stl)

<img width="298" height="224" alt="image" src="https://github.com/user-attachments/assets/8ae257d3-3d1a-4b7d-bdc7-21bb53bf9412" />


# Projet collectif de l'association ANUMBY

      Étape 1 Découverte et essai
    • Objectifs : 
                • Découvrir la « mécanique de vol » d’un drone,
                • Trouver un tuto sur le net qui correspond au drone souhaité,
                • Étudier et comprendre le programme informatique.
                  
      Étape 2 Objectifs : élaborer un cahier des charges
      Parmi les éléments importants :
    • Poids du drone. + ou – de 250g. Très important pour respecter la réglementation de la DGAC (Direction Générale  de l’Aviation Civile),
    • Charges supplémentaires en raison de la la fonctionnalité du drone (ou pas) : port de caméra (voire thermique) pour inspecter une toiture ? Port de liquide antimousse pour nettoyer un toit ? Pince ?
    • Coût
    • Ambition sur le niveau des difficultés techniques ou informatiques.
    • Taille,
    • Contrôle de vol : télécommande classique ou smartphone ?
    • Fonctions souhaitées : capacité à revenir seul à sa base, décoller ou atterrir en appuyant sur un bouton, aller à un point programmé, FPV, ..
      
Étape 3 Fabriquer le drone Anumby,
	Fabriquer l’Armature (3D ? métal ? Bois ?),
	Choisir moteur, hélices, batteries, ESC (contrôleur de vitesse) appropriés, 
	Développer les programme informatiques,
	Élaborer le PCB si nécessaire,
	Effectuer les essais.

Étape 4 Conserver sur GitHub l’ensemble de la documentation

Merci Jérôme pour la carte "mind" https://framindmap.org/c/maps/1529032/public

<img width="943" height="338" alt="image" src="https://github.com/user-attachments/assets/39938a68-7469-4ca1-8433-cf7cec1e3545" />

# Pilotage de drone 

Nous n'avons pas encore fini de préparer un session spéciale pour pilotage en extérieur mais 2 drones ont été montés avec un stock de pièces de réparation au Repair café. L'autonomie est limitée : 7 à 8 minutes sur notre drone avec une batterie de 800 mAh. J'ai commencé à constituer un stock de batteries ! 

![image](https://github.com/arnaudrco/exemples/assets/90700891/bf3b11d5-b843-4d52-a21c-7b9f28b692f8)

# Réparation de drone 

La construction et le pilotage ne sont pas toujours simples. Il y a une multitude de jouets différents. Comment réparer un drone ?  

https://github.com/arnaudrco/exemples/assets/90700891/e725ca64-9cd8-4cf5-9c53-fcca174bbfc7

Voici un peu de matériel ; pour l'instant j'ai le minimum avec batteries, moteurs, hélices...

![image](https://github.com/arnaudrco/exemples/assets/90700891/c6017137-e232-405d-aa41-1fc8244318d1)

# références

La documentation sur les drones est complexe. Nous voulons construire notre drone et le programmer. Un peu de lecture 

## drone 18650 

<img width="247" height="167" alt="image" src="https://github.com/user-attachments/assets/69b1ba46-5d0e-43cd-ad9c-0b6b7be6ccd2" />

[design](https://www.canva.com/design/DAG0NpuNszA/BFMO-BySDWptAa7XZzQ0gQ/edit) du drone 18650 ultra nano :

<img width="500" height="523" alt="image" src="https://github.com/user-attachments/assets/a5b0c378-e3ae-4202-acab-42f7200c2095" />


## arduino-drone

realisation-d-un-drone-a-base-d-arduino [firediy](https://www.firediy.fr/article/realisation-d-un-drone-a-base-d-arduino-chapitre-1)

![image](https://github.com/user-attachments/assets/df741c47-673b-42f2-b2f4-a07dbc00e92d) 

### controleur de vitesse ESC

"This project provides an Arduino sketch to calibrate up to 4 Electrical Speed Controllers (ESC) at the same time. Feel free to update this sketch if you need to calibrate more than 4 ESCs".

La lecture est passionnante

### chapitre 2

Dans cet article, nous allons voir plus en détail l'anatomie d'un drone et comment choisir ses pièces.

<img width="565" height="414" alt="image" src="https://github.com/user-attachments/assets/90e01ef3-ea1d-4636-a8cd-d3d4e36aaab8" />

https://www.firediy.fr/article/realisation-d-un-drone-a-base-d-arduino-chapitre-2

### chapitre 3

https://www.firediy.fr/article/calibrer-ses-esc-avec-un-arduino-drone-ch-3

<img width="671" height="281" alt="image" src="https://github.com/user-attachments/assets/b642dba1-b318-4702-bda6-65bdc971de30" />

Sur le depot [calibration](https://github.com/lobodol/ESC-calibration) les codes sont fournis

## esp drone

Un exemple de drone esp32 contrôlé par smartphone 

![image](https://github.com/user-attachments/assets/53310ffd-478a-4b5e-a4ee-d7a6d6b412a6)

https://github.com/Circuit-Digest/ESP-Drone

https://github.com/espressif/esp-drone

Lire le [drone à construire](https://github.com/arnaudrco/exemples/wiki/Drone-%C3%A0-construire)

# Simulation

<img width="786" height="303" alt="image" src="https://github.com/user-attachments/assets/7241c5aa-4337-4f1e-905d-2cad6c2bf8d7" />


essayez un vol simple avec Mission Planner
https://linuxtut.com/fr/e07bb935e853d20da2d0/

Installer [Mission Planner](https://ardupilot.org/planner/docs/mission-planner-installation.html)
Mission Planner was designed for native Windows installation. However, it is possible to use it under Linux (with some occasional issues) and there is a Beta version for Android OS.

[Scripts](https://ardupilot.org/planner/docs/using-python-scripts-in-mission-planner.html#using-python-scripts-in-mission-planner) Python 

https://ardupilot.org/planner/docs/using-python-scripts-in-mission-planner.html

# gestion des connaissances

Nous voulons créer un dépôt dans GITHUB avec l'arborescence suivante pour le conserver à la disposition de tous :
 en en-tête ( racine )  : Dev. !Drone ( et sous ce répertoire les sous-répertoires suivants :
-  gestion : commandes factures , références des composants, ...
-  Documentation générale
-  sous -ensemble aboutis ( de 1 à n )
-  sous -ensemble en cours de développement ou en évolution ( de 1 à n )
-  dépôt de chaque participant en fonction de leur proposition
Cette structure arborescente permettra à chacun  de suivre de près l'évolution du projet et constituera une base de gestion des connaissances afin de conserver les travaux réalisés!


# Documentation

Merci Bernard pour la documentation 

[RÉALISATION D’UN POSTE DE TRAVAIL ET DE développement PHYTON ET C POUR LA FORMATION ET L’ENTRAÎNEMENT](https://github.com/arnaudrco/exemples/blob/main/R%C3%89ALISATION%20D%E2%80%99UN%20POSTE%20DE%20TRAVAIL%20ET%20DE%20d%C3%A9veloppement%20PHYTON%20ET%20C%20POUR%20LA%20FORMATION%20ET%20L%E2%80%99ENTRA%C3%8ENEMENT.pdf)



Pages connexes :


1. [Fresque](https://github.com/arnaudrco/visio/wiki/Fresque)
1. [Changer-les-usages](https://github.com/arnaudrco/visio/wiki/Changer-les-usages)
1. [Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
1. [Status de l'association](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
1. [Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
1. [Tiers Lieu 2020](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
1. [Zéro déchet 2021](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)
1. [Visio OTOMAT 2021-2022](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Low-Tech 2023](https://github.com/arnaudrco/visio/wiki/Low-Tech)
1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [changer-les-usages](https://github.com/arnaudrco/visio/wiki/CLIMAT#changer-les-usages)
1. [Repair Café à Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
1. [Olympiade et appels à projets](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
*   [Video](https://github.com/arnaudrco/visio/wiki/Video)
*  [Mode-d'emploi-pour-ajouter-des-animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
*  [Mode-d'emploi-pour-ajouter-des-articles](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-articles)

Pour aller plus loin sur les ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204