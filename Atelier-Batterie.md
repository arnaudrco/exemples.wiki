8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Les batteries électriques sont de plus en plus présentes dans notre quotidien. Nous avions déjà commencé lors de la journée zéro déchet à faire de la récupération pour les éléments non endommagés et à réparer l’électronique de commande. Nous avons 2 soudeuses à point pour assembler des éléments au lithium. Il est déjà possible de recharger des piles alcalines classiques avec des chargeurs à impulsion ( [désulfatage](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-une-batterie-au-plomb) comme pour les batteries au plomb). Pour les éléments au lithium rechargeables qui sont endommagés, cela marche aussi !

# Batterie solaire

il existe des packs

<img width="284" height="192" alt="image" src="https://github.com/user-attachments/assets/8f0efb1e-be0c-4850-ab67-fc4e925fd881" />

Comment changer la capacité d'une batterie solaire ? 

<img width="260" height="247" alt="image" src="https://github.com/user-attachments/assets/4fe2636d-3ce5-4d42-95dc-f2b2b07e2c5a" />

J'ai commencé par les vis cruciformes sous les caches ; changer la batterie n'est pas prévu manifestement ; le démontage est accessible 

<img width="278" height="331" alt="image" src="https://github.com/user-attachments/assets/9521a49e-f172-4fb7-b238-793dafe3d357" />


Étapes générales de démontage (selon les modèles)Retirer les caches et vis extérieurs : Selon le modèle (River ou Delta), retirez les patins en caoutchouc, les clips ou les vis dissimulées sous la poignée ou le panneau supérieur (souvent à l'aide d'un tournevis cruciforme ou d'une clé Allen). 

[[1](https://www.youtube.com/watch?v=OTUValSLnrQ)] (https://www.youtube.com/watch?v=OTUValSLnrQ)

[[2](https://www.youtube.com/watch?v=T91FMXSTdUw&t=56)] (https://www.youtube.com/watch?v=T91FMXSTdUw&t=56)

# Equilibrage des charges sans électronique 

il n'est pas toujours possible de changer l'électronique ; pour 2 batteries, je vérifie manuellement les tensions ; avec quelques résistance, les tensions de 2 même batterie vont s'équilibrer

<img width="820" height="458" alt="image" src="https://github.com/user-attachments/assets/d2b90c76-6bd9-4aee-90e1-daf083f873f0" />


# Equilibrage des charges avec électronique (BMS)

une batterie au lithium mal équilibrée est souvent la cause d'une recharge insuffisante ; chaque élément doit avoir une tension minimale et maximale ; un connecteur (cercle rouge) fournit cette information à une électronique de contrôle BMS

<img width="502" height="453" alt="image" src="https://github.com/user-attachments/assets/255e0e77-528f-443d-beaa-5614a5ccbb6c" />

j'ai réalisé le montage pour une batterie

<img width="1106" height="563" alt="image" src="https://github.com/user-attachments/assets/c08028d1-7bb0-46e7-aa78-39848758472f" />

## électronique de contrôle

[source](https://zendure.fr/) 

## Surveillance des cellules de la batterie : Le BMS mesure à tout moment la tension, le courant et la température de chaque cellule de la batterie. Cela permet de s’assurer que toutes les valeurs restent dans les limites autorisées et que la sécurité n’est pas remise en cause. En cas d'écart de ces valeurs, le BMS peut réagir et prendre des mesures correctives en conséquence.
### Contrôle de la charge et de la décharge : Le BMS ne se contente pas de contrôler, mais commande également le processus de charge et de décharge. Cela permet d'éviter la surcharge ou la [décharge extrême](https://fr.zendure.com/blogs/news/batterie-trop-dechargee) des cellules de la batterie et d'adapter la charge de façon optimale à l'utilisation. Une charge et une décharge sous contrôle prolongent la durée de vie de la batterie et assurent la sécurité.
### Équilibrage des cellules (ou balancing) : Une batterie comprend plusieurs cellules. Ces différentes cellules d'un pack de batteries présentent généralement des capacités et des états de charge différents. Ces états doivent être équilibrés. Le BMS s'en charge et assure l'équilibrage des tensions des cellules afin qu’elles soient toutes chargées et déchargées uniformément.
### Gestion de la température : C’est bien connu qu’une batterie chauffe aussi bien pendant la charge que pendant la décharge. Le BMS surveille la température de la batterie (plage de fonctionnement : -40 °C à +85 °C) et active si nécessaire des systèmes de refroidissement ou de chauffage afin de maintenir la batterie dans des conditions de température optimales. Cela permet d'éviter la surchauffe et de garantir l'efficacité et la performance.
### Fonctions de sécurité : Les risques de sécurité existent partout où il y’a du courant, comme les risques d'électrocution ou d'incendie. Le BMS détecte les erreurs, comme les courts-circuits, et peut alors prendre les mesures de protection appropriées. Il s'agit par exemple de déconnecter la batterie du système afin d'éviter tout dommage.
### Evaluations et communication des données : Le BMS sert également d'interface pour la communication avec d'autres systèmes. Qu'il s'agisse de l'unité de commande du véhicule ou des chargeurs, le BMS d'une batterie permet de transmettre des données sur l'état de la batterie, l'état de charge, la capacité restante et les éventuels états d'erreur.

# Formations Stockage de l’énergie électrique et batteries d’accumulateurs (Francis).

RÉSUMÉ 
A/ Solutions nombreuses mais souvent difficiles d’accès :
1/ Divers principes de stockage envisageables :
Gravité
Inertiel
Thermique
Pression
Chimique
souvent avec l’eau (barrages),
volant d’inertie en béton avec cerclage métallique,
briques réfractaires ou procédés à changement de phase,
récupération avec stirling / modulespeltier / machine à vapeur,
récupération simple par moteur à air comprimé,
celle qui nous intéresse ici.
2/ Solution la plus accessible au niveau individuel :
Les batteries d’accumulateurs classiques, récentes et futures,
expansion à suivre pour les sodium/ions, piles à combustible, batteries à flux...
B/ Paramètres techniques spécifiques aux accumulateurs :
1/ Grandeurs physiques et unités :
tension en volt, intensité en ampère, capacité en Ah, énergie en Joule ou en Wh.
2/ Paramètres critiques et association de cellules :
résistance interne et autodécharge / montage série ou parallèle,
Instruments de mesure / appareillages de charge , de décharge et de sécurité.
C/ Récapitulatif des principaux accumulateurs :
1/ Les classiques :
Plomb, Cadmium/Nickel, Ni/Mh,
2/ Les récentes : Lithium/ions sous de nombreuses versions LiFePO4, LCO (LiCoO2),
LiMn2O4, NMC (LiNiMnCoO2), NCA,(LiNiCoAlO2), LTO (Li4Ti5O12) et Lipo.
D/ Optimisation de l’exploitation des accumulateurs :
1/ Sélectionner la technologie en fonction de l’application :
stockage dans la durée ou disposer de fortes puissances instantanées.
2/ Électronique de surveillance : BMS (Battery Management System)
Le BMS protége les accumulateurs montés en batterie et évite certains risques.
E/ Risques associés à l’utilisation des diverses technologies :
1/ Toxicité et corrosivité de certains produits :
Plomb, Cadmium, acide sulfurique, acide fluorhydrique, lithine, potasse...
pollution, danger par inhalation ou ingestion, liquides, gaz ou vapeurs corrosives.
2/ Risques associés à la température ou aux mélanges :
Lithium, hydrogène, oxygène de l’air : combustion violente voire même explosive.
F/ Réparation et recyclage des blocs batteries :
1/ Diagnostic des pannes et actions possibles :
défauts cellules ou électroniques : remplacement, rééquilibrage et régénération.
2/ Recyclage de certains éléments des blocs batteries :
récupération de bonnes cellules et de certaines parties électroniques.

Exposé [ICI](https://github.com/arnaudrco/exemples/blob/main/1729640093028_pr%C3%A9sentation%20d%C3%A9taill%C3%A9e%20batteries.pdf)

L'atelier de Chévry

![image](https://github.com/user-attachments/assets/b8842ce2-0dc5-4263-8e03-25ea7a69cade)


Témoignage de Francis de Bures 

Ce qui est navrant est de constater que sur 8 batteries de vélo, mises à la poubelle, constituées de 40 bâtons 18650, en moyenne, seuls 2 bâtons sont HS. Pour les 7 blocs restants c'est l'électronique qui est à l'origine de la panne. Et sur ces 7 blocs, même la recharge ne fonctionnait plus. Les accus récupérés sont loin d'être en fin de vie et c'est un monstrueux gâchis de les envoyer en recyclage sous forme de matériaux. Remarque importante : environ la moitié des blocs sont indémontables sans destruction donc le dépannage est en général exclu. Enfin je pense qu'avec les voitures, l'électronique est probablement plus fiable et espérons le dépannable, cependant la masse de batterie concernée est peut-être multipliée par 10 ou plus

![image](https://github.com/user-attachments/assets/000e3c74-8d38-43d4-99f7-26cf5e235fa6)


# Soudeuse à point de Maxime

![image](https://user-images.githubusercontent.com/90700891/198523861-ffee6f81-1d6e-445f-982d-e91c13f8b7ba.png)

Elements 18650 assemblés

![image](https://user-images.githubusercontent.com/90700891/198523994-25b4ad7d-2528-44b9-b8b7-c34d36f26e70.png)

# trottinette électrique

La trottinette électrique utilise un pack  d'éléments standards assembles dans un boîtier étanche. Le montage n'est pas facile mais nous avons une soudeuse spéciale (soudure par point) pour les fixer qui fait des étincelles ! 

![image](https://user-images.githubusercontent.com/90700891/213367403-077b3194-9850-4deb-880a-2bc504883820.png)

Une installation de soudeuse à point réglable par impulsions a également été installé à demeure 

# soudeuse à point du Proto

Il faut plus de 100 A de courant. C'est une soudeuse à point réglable par impulsion branchée sur une batterie de voiture 42 Ah capable de gérer des pointes de courant pour le démarreur de plus de 150 A.

![image](https://user-images.githubusercontent.com/90700891/227153222-f37ec97b-5c9d-422e-8c10-60a2b5db2028.png)

Les appareils portatifs ont des batteries souvent en panne ; elles sont souvent constitués d'éléments standards ; on peut les réparer 

![image](https://user-images.githubusercontent.com/90700891/226549248-64311ab8-fd4e-4340-8b22-ef59c3cceaa0.png)

J'ai installé une batterie de démarrage de voiture reliée sur soudeuse à point réglable par train d'impulsions ; elle est dans le carton emballage de la batterie étiqueté  

![image](https://user-images.githubusercontent.com/90700891/226548287-62580d3d-6328-4e79-a80c-949fe089ba56.png)

voir la vidéo

https://github.com/arnaudrco/exemples/blob/main/PROTO/soudure.mp4


# test de batterie 18650

mode d'emploi de Michel [ici](https://github.com/arnaudrco/exemples/blob/main/2022-12-18_mise%20en%20route%20Testeur%20de%2018650.pdf)

![image](https://user-images.githubusercontent.com/90700891/212460462-f92d117d-b4e4-47f1-a8bb-69fc5b5ed691.png)
Les batteries sous forme de bloc des powerbanks peuvent aussi revivre

![image](https://user-images.githubusercontent.com/90700891/227504481-7d3b4007-8ebf-4ad4-9bb0-3e1c197bc04b.png)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)

![image](https://user-images.githubusercontent.com/90700891/197820657-c162bd87-87d9-4743-9c74-4accb08cc7be.png)

aller plus loin avec l'exposé de l'opération "zéro déchet" réalisée au marché d'Orsay [ici](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)

Pages connexes :
*  [Chargeur-de-piles-jetables](https://github.com/arnaudrco/exemples/wiki/Chargeur-de-piles-jetables)
*  [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
*  [désulfatage](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-une-batterie-au-plomb)
*  [BMS pour batterie de vélo](https://github.com/arnaudrco/exemples/wiki/V%C3%A9lo)
*  [stockage-d'énergie](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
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
1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)