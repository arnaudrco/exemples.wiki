8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organisation et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/exemples/assets/90700891/5f86de23-b9ad-4dc3-b723-a82d7cba6403)

Jeter les piles ? J'ai cherché à remplacer les piles jetables par des piles rechargeables ; mais c'est possible de régénérer des piles de 5 à 10 fois si la tension n'est pas trop faible et le module calcule meme l'état de la pile avec une estimation de sa résistance interne tout seul. 

<img width="303" height="160" alt="image" src="https://github.com/user-attachments/assets/220f557c-31d3-44c3-bb70-1cf4ce869293" />

# RegenPile

<img width="258" height="311" alt="image" src="https://github.com/user-attachments/assets/fd8257df-1765-4f9f-9896-f2461d8be309" />

chargeur de pile à courant continu, projet REGENPILE Anumby

Projet de fabrication à très bas coût d’une carte électronique universelle pour recharger les piles alcalines non rechargeables, tout format ! Eh oui ! elles se rechargent très bien une bonne poignée de fois. Le coût de revient de ce chargeur est de 4 € avec affichage et réglage de la tension voulue, et est compatible avec toutes les piles 1.5V rondes ou plates (genre LR44 ou CR2032), y compris les piles 9V et 12V.

<img width="549" height="585" alt="image" src="https://github.com/user-attachments/assets/a2b18fc2-e438-4eb1-b47d-bef087875555" />

## Composants

<img width="291" height="221" alt="image" src="https://github.com/user-attachments/assets/3e0924ab-407e-4fe6-88ab-0d9c1a9e045e" />


documentation [ICI](https://github.com/arnaudrco/exemples/blob/main/Regen-pile/0notice%20regenpile%20V2.3.pdf)

les fichiers Gerber pour réaliser le circuit imprimé sont [ICI](https://github.com/arnaudrco/exemples/blob/main/Regen-pile)

Nous avons réalisé plusieurs circuits sur une seule plaque (PCB) puis ils ont été découpés

<img width="298" height="377" alt="image" src="https://github.com/user-attachments/assets/2f2db508-1119-4ecc-b021-bcdb6ce14822" />

le fichier du circuit Gerber affiché sur Kicad 

<img width="436" height="467" alt="image" src="https://github.com/user-attachments/assets/14f401e3-5492-4726-adb9-fce8520b2744" />

Gilles en train de découper des PCB

<img width="234" height="414" alt="image" src="https://github.com/user-attachments/assets/296c01a1-d539-4d29-aa5f-5b685632c29b" />

Article [anumby](https://www.anumby.org/projet-regenpile/) 

<img width="469" height="191" alt="image" src="https://github.com/user-attachments/assets/ab4ef3a4-3724-415b-be14-b446bb3da52a" />

# chargeur de pile arduino avec impulsions

<img width="628" height="569" alt="image" src="https://github.com/user-attachments/assets/b730db7c-62ef-47b0-9a7a-7fe0ba535287" />


Réalisation d'un économiseur de pile jetable avec un module arduino, un écran ( ancien écran LCD Nokia 5110 ), des résistances et 2 transistors par bloc de recharge

![image](https://github.com/arnaudrco/exemples/assets/90700891/8b7183fb-0098-4de1-bff0-425284a7d10f)


Il existe des modèles commerciaux ; ils sont plus difficiles à trouver maintenant et le mien était en panne ; j'ai cherché à le réparer. 

![image](https://github.com/arnaudrco/exemples/assets/90700891/8de51f17-b3f1-4283-871d-038a5cb2e84b)

# méthode

le brevet (ref 3) est maintenant dans le domaine public ; j'ai construit un module simplifié à impulsion ; la version à courant continue RegenPile est encore plus simple , très économique et presque aussi efficace.

La méthode de "régénération" est par impulsion de charge pendant 50 ms à 100 mA, puis une décharge de 2 ms à 50 mA.
La tension de la pile en charge est moyennée sur les 32 mesures. La quantité d'énergie est calculée en tenant compte des impulsions et des ratios charge/décharge.

* 5*32 = 160 cycles en 10 secondes.
* une lecture de la tension sans charge
* une lecture de la tension avec un débit de 50 mA.

la résistance interne donne une indication de la "santé" de la pile ( < 3 ohms ) .

## version ATT85

la version ATT85 utilise une référence de tension donnée par un régulateur de tension réalisé avec une diode Zener externe : elle fournit une tension fixe de 2.5 V

![image](https://github.com/arnaudrco/exemples/assets/90700891/d1b8ab5c-630c-4f31-944c-006060ad896f)

## version arduino nano

Le modèle a été testé sur une pile alcaline qui a fourni 1.7 V en fin de charge

![image](https://github.com/arnaudrco/exemples/assets/90700891/b03ae5f7-c5ac-4d39-8cc5-a1134dc8ac5f)

Code arduino [ici](https://github.com/arnaudrco/exemples/blob/main/chargeur/chargeur.ino)

La référence de tension est donnée par la sortie 3.3 V directement fournie par l'arduino nano ( fil noir entre pin REF et 3.3 ) voici le premier prototype 

![image](https://github.com/arnaudrco/exemples/assets/90700891/bcd9852d-04b9-4f67-bc88-6b193b60defe)

## version double avec nano v3

pour installer cette [famille-de-cartes](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino#une-famille-de-cartes)

    https://raw.githubusercontent.com/dbuezas/lgt8fx/master/package_lgt8fx_index.json

nano v3 que l'on trouve aussi comme mini EVB ou "green logic" 

![image](https://github.com/arnaudrco/exemples/assets/90700891/41e255fd-9ef6-4a63-bf92-b4c781edf57c)

Sortie du signal DRAIN sur le transistor 2N7000 

![image](https://github.com/arnaudrco/exemples/assets/90700891/17fbc7a8-58f1-4f3c-a902-528f56e6eb8d)

J'ai réalisé un double bloc de charge pour l'installer dans l'ancien chargeur de pile 

![image](https://github.com/arnaudrco/exemples/assets/90700891/1e2f72aa-2abb-456f-bbbb-8cfd5ef95cf8)

Code arduino [ici](https://github.com/arnaudrco/exemples/blob/main/chargeur/board_5110_chargeur_EVB/board_5110_chargeur_EVB.ino)


# références

1) https://stockage.paleo-energetique.org/les-piles-alcalines-sont-rechargeables-de-karl-kordesch/

2) https://github.com/kotec-le-raleur/regenerateur_pile_alcaline

3) brevet

https://patents.google.com/patent/WO2013126520A1

<img width="475" height="806" alt="image" src="https://github.com/user-attachments/assets/2846e138-6fb5-4848-8ce1-97503bda32d6" />


Pages connexes :
1. [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
1. [Exemples](#Exemples)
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

1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
