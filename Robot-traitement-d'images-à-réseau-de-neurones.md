8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Article https://www.anumby.org/jeux-de-neurones/

Le robot va-t-il reconnaître les chiffres posés sur le plateau pour jouer au Mastermind avec les enfants ?

![image](https://github.com/arnaudrco/exemples/assets/90700891/87896e1c-42e4-4617-b525-a0d1a034b1d5)

Fabrication de robots à Bures sur Yvette

![image](https://github.com/arnaudrco/exemples/assets/90700891/f64e74f4-9a1f-4798-a11d-9b9489d3de18)

Séance de robotique à Bures sur Yvette

![image](https://github.com/arnaudrco/exemples/assets/90700891/ed6ef1fc-808a-45fd-ae2a-ee2fee5bbe83)

Test avec une télécommande 

![image](https://github.com/arnaudrco/exemples/assets/90700891/d726a06b-1141-4fa2-9617-b8ef53ad1d2b)

L'image est transmise sur un PC, une lumière verte s'allume sur le robot : la lettre "3" est reconnue

![image](https://github.com/arnaudrco/exemples/assets/90700891/688d0749-7ae6-485e-a7f3-1099f8cecd45)


Opération robotique avec réseau de Neurones à Bures sur Yvette avec le Service Jeunesse [ICI](https://github.com/anumby-source/AnumbyMasterMind/blob/main/Pr%C3%A9sentation/Presentation.pdf). Le code du programme de reconnaissance de formes du Robot Service Jeunesse 2024 pour jouer à MASTERMIND est [ICI](https://github.com/anumby-source/AnumbyMasterMind/tree/main)

# Robot à réseau de neurones

## réseau de neurones

![image](https://github.com/arnaudrco/exemples/assets/90700891/009d9d08-bdf2-4e20-b27f-85db41f3fa32)


Le code du programme de reconnaissance de formes du Robot Service Jeunesse 2023 est [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/MasterMind/formes.py)

![image](https://user-images.githubusercontent.com/90700891/225354602-321ee792-e8e4-466e-bd4d-c00241e9d30f.png)

Présentation de Chris [ici](https://github.com/anumby-source/RobotServiceJeunesse2023/blob/main/Pr%C3%A9senations/Apprentissage%20neuronal.pdf)

## performances

Extraite du site https://qengineering.eu/deep-learning-with-raspberry-pi-and-alternatives.html

Raspberry Pi 4 B 4x Cortex-A72 CPU VideoCore VI GPU
**32 GFLOPS**

Sipeed Maix Go 2x RISC-V 64-bit CPU 800 MHz - 8 MB 
**0,5 TOPS**

Intel Neural Stick 2 Intel Movidius Myriad X 16 SHAVE cores
**1 TOPS**

Orange Pi AI Stick Lite Lightspeeur NPU
**2.8 TOPS**

Le traitement neuronal est effectué par un processeur (KPU) spécifique traitant par tranches (layer) le calcul tensorflow

![image](https://user-images.githubusercontent.com/90700891/229030408-319c46aa-c8b5-4215-a599-2ebcbb892fd6.png)

l'architecture complète

![image](https://user-images.githubusercontent.com/90700891/229032085-a86799f0-e7e8-4340-bc83-7a8377a02a0a.png)

# applications

les applis sont bluffantes pour un matériel très économique 

Documentation Sipeed Maix M1s [ici](https://wiki.sipeed.com/hardware/en/maix/m1s/other/start.html)
![image](https://user-images.githubusercontent.com/90700891/225840590-3b1a0640-b95a-4407-8eb1-91449aa9591a.png)

https://maixhub.com/welcome

les cartes MAIX ( K210 ) fournissent des réseaux (nn) ; une application panneaux de signalisation : le robot peut reconnaître des panneaux

![image](https://user-images.githubusercontent.com/90700891/226553077-8552ba7d-3cc9-4fed-9d02-302aa362ebb3.png)

reconnaissance de caractères manuscripts

https://dl.sipeed.com/shareURL/MAIX/M1s/M1s_Dock/7_Firmware/demo_bin/tinymaix_mnist_demo

## installation Python

Test de l'installation de maixpy3 https://github.com/sipeed/MaixPy3

![image](https://user-images.githubusercontent.com/90700891/229555749-36197f77-0004-400c-8f6c-1717dbfd73be.png)

sudo apt update && sudo apt install libjpeg-dev gcc libopencv-dev -qq -y && wget http://mirrors.kernel.org/ubuntu/pool/main/libf/libffi/libffi6_3.2.1-8_amd64.deb && sudo apt install ./libffi6_3.2.1-8_amd64.deb -qq -y

pip install pybind11

python3 -m pip install pybind11 

python3 -m pip install maixpy3

Il reste des réglages à faire ; pas encore d'environement à distance rpyc https://github.com/sipeed/rpyc_ikernel ; mais c'est renversant !

![image](https://user-images.githubusercontent.com/90700891/229554339-e6d566fb-f1ee-4b40-a0e6-f521b746c72f.png)

# références

Nous avions des enfants ayant tous des notions de programmation. Mais comment leur expliquer les réseaux de neurones ? Un calculateur exécute un programme sur un calculateur mais pour un réseau de neurones nous avons avec tous les neurones des milliards de calculateurs. Et il n'y a pas de programmation mais un apprentissage à partir de base de données pour régler les coefficients des réseaux de neurones. 

J'utilise les réseaux de neurones pour la vision des chiffres : ils peuvent servir aussi pour les formes, les contours ou le mouvement. Savez vous qu'une grenouille peut mourir de faim devant une mouche, sauf si la mouche s'envole : la grenouille qui détecte les mouvements l'attrape avec une grande précision ! 

![image](https://github.com/arnaudrco/exemples/assets/90700891/bb238492-c84c-40d3-b904-764337cd9c50)


## Vision de la Grenouille

Les réseaux de neurones sont composés de plusieurs couches. La vision de la grenouille est un exemple de vision particulière : la grenouille analyse le mouvement et détermine ses actions : " Lorsqu'elle perçoit un petit objet sombre de forme approximativement convenable (celle d'un ver ou d'une mouche par exemple) qui pénètre dans son champ visuel et s'y déplace de manière erratique, elle lance sa langue pour l'attraper avec extraordinaire précision qu'il y ait réellement une proie ou non. Si l'objet est un peu plus gros (toujours sombre et en déplacement), elle lui saute dessus afin de le mordre (ex : un chiffon). Enfin si cet objet est trop gros, elle s'enfuit (prédateur éventuel)."

http://vision.animale.free.fr/grenouille.htm 

![image](https://github.com/arnaudrco/exemples/assets/90700891/46756b01-9c59-4b63-93fb-2c756b5ffd13)

## Logiciel Pytesseract

Utilisation du logiciel [Pytesseract](https://github.com/Vinexy/Live-Video-Text-Detection-Using-Pytesseract-OpenCV) avec un espcam [ICI](https://github.com/ESP32-Work/Text-Recognition-ESP32-CAM/tree/main)

![image](https://github.com/arnaudrco/exemples/assets/90700891/cb246f6a-dd8e-4ea7-a0e7-7392e96b84eb)

    pip install numpy 
    pip install opencv-python 
    sudo apt install tesseract-ocr -y
    pip install pytesseract

code python testé [ICI](https://github.com/anumby-source/developpement-voiture/blob/main/webin.py)

Nous avons essayé sur une webcam 

![image](https://github.com/arnaudrco/exemples/assets/90700891/0fa6d416-a6bb-486f-8864-c7dbaf8c8b25)


1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Développement IA en Python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)