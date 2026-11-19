8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organisation et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/exemples/assets/90700891/5f86de23-b9ad-4dc3-b723-a82d7cba6403)

Ce n'est pas toujours une réussite et il ne faut pas être pressé ; en commençant à 12h, pour 2 piles AAA , la tension augmente lentement de 2.58 jusqu'à presque 3 V en une journée.

<img width="466" height="326" alt="image" src="https://github.com/user-attachments/assets/ee54d9a4-a629-41f2-9914-cb79fdea0771" />


# Chimie des piles

Comment recharger une simple pile ? les premières piles étaient simples et robustes

<img width="1300" height="652" alt="image" src="https://github.com/user-attachments/assets/5d46bb30-5ada-46b0-8621-3c370611282d" />

une pile moderne n'a plus de "carapace" en zinc : la recharge peut endommager la pile 


Une cellule comprend principalement :

    une électrode négative et une électrode positive ;
    un électrolyte, où se déplacent des ions ;
    un séparateur, qui laisse passer les ions mais empêche les électrodes de se toucher.

Pendant la décharge

Une réaction d’oxydation libère des électrons à une électrode. Ces électrons circulent dans le circuit extérieur et alimentent l’appareil. À l’autre électrode, une réaction de réduction les consomme.

En parallèle, des ions se déplacent dans l’électrolyte afin de maintenir l’équilibre électrique. Le courant électrique dans le circuit extérieur correspond donc au déplacement des électrons ; dans l’accumulateur, le transport de charge est assuré par les ions.
Pendant la recharge

Le chargeur impose un courant dans le sens opposé à celui de la décharge. Il pousse ainsi les électrons à circuler en sens inverse dans le circuit et provoque le déplacement inverse des ions. Les réactions chimiques sont alors inversées, autant que possible.

La recharge ne « remet » pas simplement de l’électricité dans la pile : elle convertit de l’énergie électrique en énergie chimique.Une cellule comprend principalement :

    une électrode négative et une électrode positive ;
    un électrolyte, où se déplacent des ions ;
    un séparateur, qui laisse passer les ions mais empêche les électrodes de se toucher.

Pendant la décharge

Une réaction d’oxydation libère des électrons à une électrode. Ces électrons circulent dans le circuit extérieur et alimentent l’appareil. À l’autre électrode, une réaction de réduction les consomme.

En parallèle, des ions se déplacent dans l’électrolyte afin de maintenir l’équilibre électrique. Le courant électrique dans le circuit extérieur correspond donc au déplacement des électrons ; dans l’accumulateur, le transport de charge est assuré par les ions.
Pendant la recharge

Le chargeur impose un courant dans le sens opposé à celui de la décharge. Il pousse ainsi les électrons à circuler en sens inverse dans le circuit et provoque le déplacement inverse des ions. Les réactions chimiques sont alors inversées, autant que possible.

La recharge ne « remet » pas simplement de l’électricité dans la pile : elle convertit de l’énergie électrique en énergie chimique.

<img width="649" height="619" alt="image" src="https://github.com/user-attachments/assets/940f1280-b665-4737-a00c-ccdd43a26380" />

source pressbooks.openedmb.ca

# REGENPILE rustique

Comment avoir un montage rustique pour recycler des piles ? j'utilise un transistor pour avoir un générateur de courant constant plus facile à souder qu'un régulateur type AMS117 très pratique pour avoir un générateur de courant ou de tension.

<img width="390" height="188" alt="image" src="https://github.com/user-attachments/assets/d044e13d-1464-4c92-af5d-9ec98476b6ba" />


## avec un pont de résistance

un pont de résistance détermine une tension V , une résistance R donne un courant I = V/R constant 

<img width="183" height="233" alt="image" src="https://github.com/user-attachments/assets/b9871be8-281f-4cbe-8f1d-a25dc36c4621" />

## avec une diode Zener ou 2 simples diodes

l'idéal est de prendre un zener pour etre indépendant de la tension ; voici un montage alternatif avec deux diodes ; R vaut 47 ohms pour donner un courant constant

<img width="725" height="692" alt="image" src="https://github.com/user-attachments/assets/654b8fce-5152-4149-8e1b-1c7dac0c7bd1" />

une diode fournit une tension constante de 0.7 Volts : la tension de référence est cette fois indépendante de la tension d'alimentation.

## avec un vieux transistor au germanium

<img width="425" height="490" alt="image" src="https://github.com/user-attachments/assets/50acf124-5943-406c-a683-9e32fa610768" />

Sur des vieilles radios il existait des transistors au germanium ; ils ont une tension de seuil très faible pour faire passer me courant (état conducteur à partir de 160 mV ).  J'utilise la différence de tension entre germanium et silicium ( 600 mV )pour éviter l'achat d'une diode zener spécifique

<img width="305" height="327" alt="image" src="https://github.com/user-attachments/assets/9dcb8773-272f-49c5-aa64-985687ebfb19" />

il s'installe même sur une des premières plaques PCB du projet REGEN ; les composants tiennent largement sur un petit coin en haut

<img width="367" height="401" alt="image" src="https://github.com/user-attachments/assets/31d46e17-3cd0-47fa-8b85-792d19c71c83" />


## mesure du courant

Un voltmètre numérique n'est pas très sensible pour les faibles courants ; j'ai construit le mien à partir d'un vieux modèle analogique à aiguille ; avec une résistance de 2 ohms la chute de tension est réduite à 100 mV pour mesurer un courant de 15 mA !

<img width="768" height="694" alt="image" src="https://github.com/user-attachments/assets/d77eca01-ea63-4f1e-b546-7af39f1ae4e1" />


# REGENPILE programmable

En cours. Un module programmable permet de créer une animation lumineuse avec des voyants en plus de l'afficheur. Fred propose d'utiliser un micro circuit économique stm8s003 : quelques dizaines de centimes

<img width="466" height="337" alt="image" src="https://github.com/user-attachments/assets/81e27bee-fe81-41f5-8e13-d7c6c86c9db8" />

Pour l'instant seule la fontion voltage est testée. Cela fait beaucoup de fils pour simplement avoir un voltmètre. Et il marche !

<img width="544" height="717" alt="image" src="https://github.com/user-attachments/assets/2795b89d-a945-49f9-9398-211be401774d" />

[CODE](https://github.com/arnaudrco/exemples/blob/main/Regen-pile/voltmetre.cpp)

# [Chargeur à impulsion](https://github.com/arnaudrco/exemples/wiki/Chargeur-de-piles-jetables)

Jeter les piles ? J'ai cherché à remplacer les piles jetables par des piles rechargeables ; mais c'est possible de régénérer des piles de 5 à 10 fois si la tension n'est pas trop faible et le module calcule meme l'état de la pile avec une estimation de sa résistance interne tout seul. 

<img width="303" height="160" alt="image" src="https://github.com/user-attachments/assets/220f557c-31d3-44c3-bb70-1cf4ce869293" />

# RegenPile

un boitier bien mystérieux pour les piles AA ou AAA

<img width="408" height="588" alt="image" src="https://github.com/user-attachments/assets/73e28e5f-0d06-426c-aa4e-059886efa182" />

Plein de modèles de piles sont ainsi recharger depuis les piles boutons aux piles 9V. Un boitier pour recharger est possible tous ces modèles .. avec deux écrous longs 

<img width="721" height="463" alt="image" src="https://github.com/user-attachments/assets/c1d0dbeb-5209-440e-8add-cc455c480b54" />

## chargeur de pile à courant continu

voilà de quoi économiser bien des piles 

<img width="258" height="311" alt="image" src="https://github.com/user-attachments/assets/fd8257df-1765-4f9f-9896-f2461d8be309" />

projet REGENPILE Anumby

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

# Liens

* [recyclage](https://github.com/arnaudrco/exemples/wiki/Recyclage)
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
