8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Sommaire:
* [Réalisations Énergie renouvelable](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
***
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

Il existe des contrôleurs tout fait pour optimiser la puissance fournie, comme ici avec une éolienne ; nous allons nous amuser à regarder comment cela marche ensemble. 

Avec les panneaux solaires ou les éoliennes prises en exemple, nous travaillons avec des tensions faibles donc les expérimentations sont très accessibles. Pour les débutants comme moi sur les alimentations de puissance j'ai ajouté un chapitre sur les capacités commutées pour obtenir des doupleurs/tripleurs de tension avec peu de composants : cela permet ainsi une transition vers les plus fortes tensions et plus de puissance

Un chapitre a aussi été ajouté pour parler des "bucks" : les convertisseurs de tension que l'on peut acheter comme des boîtes noires. Ils sont assez fragiles : montez votre propre convertisseur vous même ou simulez le ! 

![image](https://user-images.githubusercontent.com/90700891/208627497-ed8a104b-8eb1-4537-a03b-e99aede27905.png)

# adaptation de puissance par un rhéostat 

Les panneaux solaires n'ont pas une réponse linéaire suivant le soleil reçu : la puissance s'écroule lorsque nous avons une charge trop forte : les cellules ne répondent pas à la demande de courant 

![image](https://user-images.githubusercontent.com/90700891/200508111-f8028632-f912-4c6f-adba-7586806d8f88.png)


Amusez vous à tester vos panneaux si la lumière est faible par temps couvert pour trouver ce seuil

![image](https://user-images.githubusercontent.com/90700891/206998218-4025c09a-add5-43e3-8b5a-1d410fcc4885.png)

avec un rhéostat de 220 ohms, nous ajustons la résistance en ne réalisant cette expérience qu'un court instant : le rhéostat ou la résistance de charge va chauffer fortement avec la lumière reçue : 250 W pour le panneau Sanyo en plein soleil

![image](https://user-images.githubusercontent.com/90700891/206998689-a09815f8-46a1-4e03-9442-cdd99e34ce7a.png)

La puissance est inversement proportionnelle à la résistance de charge : 30 V avec une résistance de 50 ohms fournit 18 W 

![image](https://user-images.githubusercontent.com/90700891/206999030-944e3485-aa39-4a20-9ba0-f8ce1b854b58.png)

# adaptation de puissance par un découpage de la tension PWM  (Pulse Width Modulation)

Pour réduire la tension délivrée à 30V environ pour un panneau de 36V, un découpage de la tension PWM va remplacer notre rhéostat

![image](https://user-images.githubusercontent.com/90700891/219576937-65a7f23f-01ff-4f8e-b0ad-0a552393ef5e.png)



Boîtier en cours de montage avec une LED et un potentiomètre pour contrôler le rapport cyclique du PWM

![image](https://user-images.githubusercontent.com/90700891/205485093-ce0ca1ba-9781-4adc-a6d3-4c59d00a811e.png)


Avec un arduino nano, j'ai réalisé un module PWM expérimental : Arduino compartiment en haut et étage MOSFET IRF44 en bas . La tension relevée sur le chauffe eau électrique atteint un maximum de 22v sans soleil en variant la valeur du découpage PWM

![image](https://user-images.githubusercontent.com/90700891/205485046-65dbcc18-6b10-4978-8723-5308af8b40c5.png)

Condensateur de filtrage pour lisser la tension du panneau

![image](https://user-images.githubusercontent.com/90700891/206900274-d0f23f10-3cfe-4164-81ee-cb47070662a1.png)

pour alimenter l'arduino directement à partir du panneau solaire de 30V environ, j'ai choisi un abaisseur de tension à 5V 

![image](https://user-images.githubusercontent.com/90700891/208442881-ca7adb36-7db1-4275-98ff-4e3b5996b2ea.png)

un esp8266 a une meilleure plage de contrôle du PWM : 1024 pas de numérisation au lieu de 256 pour arduino

https://github.com/arnaudrco/exemples/connaitre-sa-consommation/pwm-esp

![image](https://user-images.githubusercontent.com/90700891/201928118-e9c45bc9-ebe5-48b5-b17c-db2715e8f798.png)

le montage utilise un transistor 2N2222 pour amplifier le signal vers le MOSFET, ou allumer une petite ampoule

![image](https://user-images.githubusercontent.com/90700891/202277779-9ee9a58f-675d-4df2-ba0e-8a6504ecdf72.png)

# adaptation optimisée de tension en entrée

Le rendement chute si la charge est trop forte. Un PV de 18V fonctionne de façon optimale avec une tension de 15V. L'adaptation entre le PV et plusieurs appareils en sortie est réalisée avec plusieurs MOSFETs. J’utilise un 7805 pour simuler un générateur de courant constant en haut très semblable au fonctionnement d'un PV sur la plaque du haut ; ce qui est agréable c'est que je peux simuler plusieurs courants sur la plaque du bas ( chauffe eau, charge batterie ...)  en ajoutant des MOSFET sur les multiples sorties d'un arduino en bas à droite de la photo.

![image](https://user-images.githubusercontent.com/90700891/216355045-a02bc8db-9aa5-4790-8307-c77ff60cf6e5.png)

Le générateur de courant pour simuler le panneau solaire est réalisé avec un régulateur de tension 5V (LM7805) et une résistance R tel que pour un courant i voulu R i = 5V

Le code pour réguler la tension en 15V est [ici](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/PWM/pwm-15V/pwm-15V.ino)

Un pont diviseur par 10 fournit la tension d'entrée A0 de l'arduino

![image](https://user-images.githubusercontent.com/90700891/216665793-4f8bc240-6a4c-42c2-9bb7-10a5b3a8c0c7.png)

Un MOSFET contrôle la sortie (D) ; la masse (0V) est relié à (S) ; l’entrée (G) est reliée à la sortie D2 de l'arduino 

![image](https://user-images.githubusercontent.com/90700891/216667372-b785d167-417f-4f5d-a2b3-9208fca4960a.png)

Le suivi de la tension d'entrée donne une bonne approximation pour avoir la puissance maximale

![image](https://user-images.githubusercontent.com/90700891/218121061-6b277076-0257-4ffa-ad24-480d3dc4c78f.png)

Le suivi de la tension d'entrée est une première étape. Nous allons programmer un contrôle optimal de la puissance de sortie dans le chapitre suivant

J'ai testé le prototype avec un domino, une resistance de charge ; une led clignote pour indiquer la charge sur une période de 5 secondes

![image](https://user-images.githubusercontent.com/90700891/219068812-fc2fdd8e-2f77-43f9-b1ae-3eed4ccb0a12.png)

# doubleur de tension

La tension des panneaux est faible pour notre résistance : nous réalisons un doubleur de tension en associant 2 MOSFETs N et P, une diode et un condensateur C. L'entrée est à 1 (+Vdd phase 1) puis à 0 (-Vbb phase 2). Les MOSFETs servent d’interrupteurs : pendant la première phase le MOSFET N conduit le courant, puis pendant la deuxième phase, c'est au tour du MOSFET P 

![image](https://user-images.githubusercontent.com/90700891/220939707-1bbed476-5042-461b-8635-a73a8fe618ee.png)

Le condensateur est chargé avec une tension V pendant la première phase. Avec les interrupteurs, le condensateur est commuté vers le haut ( flèches rouges) pendant la deuxième phase et fournit une tension 2 V

![image](https://user-images.githubusercontent.com/90700891/221359122-e6115699-9ce5-4cf7-9eb3-91ad51b9a063.png)

J'ai utilisé un circuit doubleur avec un pont en H : la capacité se charge avec l'interrupteur S1 et S4 à une tension V, puis se décharge à une tension 2 x V avec les interrupteurs S2 et S3

![image](https://user-images.githubusercontent.com/90700891/220964521-409b8a2e-4f8a-4770-b4dd-94dd7be65e6f.png)

le circuit sert pour commander des moteurs, mais il fonctionne très bien avec notre PV

![image](https://user-images.githubusercontent.com/90700891/220963435-39f4fe84-067d-44b8-aa68-fca0ae4c9d33.png)

Le montage fonctionne à merveille ! nous obtenons très facilement une tension de 30 V pour une entrée de 15V  ; en utilisant le 2° pont en H du circuit, le montage devient un tripleur de tension en ajoutant une autre diode et un condensateur.

![image](https://user-images.githubusercontent.com/90700891/221359982-79710af1-bdbf-4cc2-95a1-f9e9dcc92b0e.png)

![image](https://user-images.githubusercontent.com/90700891/220981095-97972697-ae6c-4745-8e69-fd28e3f2d066.png)

code utilisant un pont en H L298 [ici](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/PWM/pwm-enable/pwm-enable.ino)

J'ai également réalisé un doubleur avec deux sorties du L298 M1(out1) et M2(out2) : 

![image](https://user-images.githubusercontent.com/90700891/221396795-24b2cc1a-8d6b-4a0b-885f-5afc5274cb51.png)


![image](https://user-images.githubusercontent.com/90700891/221396264-2a36b1b7-31d0-4428-90e4-8215b4c512ad.png)

les deux sorties M1 et M2 sont en opposition de phase

![image](https://user-images.githubusercontent.com/90700891/221396631-58482c67-cd46-4699-8207-32849e0366f0.png)

Nous obtenons en sortie du pont de diodes une tension double

# adaptation de puissance optimale par MPPT

L'adaptation entre le PV et un autre appareil est possible avec un logiciel MPPT (suivi du point maximal de puissance) pour fonctionner à la tension optimale pour une puissance de sortie maximale. MPPT suit un algorithme de recherche de puissance maximale https://github.com/viktor-ktorvi/MPPT-Reinforcement

J'ai réalisé une modélisation simplifiée en assimilant le panneau à un générateur de courant d'intensité i alimentant la resistance de charge r, PWM le rapport cyclique de modulation (variant de 0 à 100% ) . Nous traçons en rouge la courbe fournissant la puissance P = r i^2 / PWM en supposant que le voltage fourni par le  générateur de courant peut être infini. Une forte capacité garde la tension constante.  Notons V est voltage maximal fourni par le panneau : en général 18 ou 36 V. Nous traçons en bleu la puissance maximale P = V^2 PWM / r. Nous traçons sur les abscisses (x) PWM et en ordonnée (y) la puissance normalisée à 1. Le point d'intersection donne le point optimal de fonctionnement. La puissance optimale est obtenue pour P V = r i

![image](https://user-images.githubusercontent.com/90700891/218126134-2ad3ea9b-33cf-4a26-9f45-37fc09a95838.png)

La mesure du voltage va se faire entre la résistance de charge et la masse. Nous allons cette fois utiliser un MOSFET P avec un transistor 2N2222 pour commander le signal C vers le MOSFET

![image](https://user-images.githubusercontent.com/90700891/218298621-492dd012-1634-4b92-9058-f0792d5bedee.png)

Pour arduino, le programme le plus simple MPPT calcule le maximum localement ( optimum par essai successif perturb/observe P&O )  expliqué https://imperix.com/doc/implementation/maximum-power-point-tracking-mppt avec un code pour arduino [ici](https://github.com/arnaudrco/exemples/blob/main/mppt/mppt.ino)

![image](https://user-images.githubusercontent.com/90700891/204731949-b76e9819-156a-49d9-b7ca-103d905f5514.png)

La méthode de détection de l'algo qui recherche un optimum local est très sensible à un sous optimum local. Une autre méthode : je définis une plage de recherche de taille quelconque, avec deux seuils 1/3 et 2/3 pour avancer, reculer, ou rester sur le meilleur optimum obtenu. Un autotest a été ajouté pour le faire fonctionner en PMW suivant la valeur d'un potentiomètre mis sur A0  avec un code pour esp [ici](https://github.com/arnaudrco/exemples/blob/main/mppt-esp/mppt-esp.ino)

# Montage mixte MPPT et PWM

L'algorithme perturbe et observe PO classique est local il ne fonctionne pas bien lorsqu'il y a plusieurs mppt , il y a compétition et il génère du pompage. Il faudra aussi ajouter un routeur entre autoconsommation et autonomie. L’algorithme proposé travaillant par secteur donc globalement donne de bons résultats

J'ai testé la mise en parallèle d'un MPPT du commerce ( test réalisé avec micro onduleur enphase M215  et GMI 350) et le PWM avec contrôle de la tension d'entrée réglée à 30 V

![image](https://user-images.githubusercontent.com/90700891/218266790-cdb9a334-4aac-4007-a684-d185abe7d7d7.png)

## faible ensoleillement ( matin, soir ...) : avantage PWM

le MPPT a du mal a se mettre en route pour fournir de l'énergie ; le PWM arrive à alimenter la résistance

## ensoleillement moyen ( nuages ...) : avantage MPPT

le MPPT fait descendre le voltage sous 30 V, le PWM s'éteint

pour éviter un seuil brutal à 30V j'ai réalisé une adaptation linéaire entre 30 et 25V ; une diode LED clignote sur une période de 5 secondes pour vérifier le niveau PWM [ici](https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation/PWM/pwm-30V-led)

![image](https://user-images.githubusercontent.com/90700891/219674248-208eb011-0954-4bc7-8e3e-82a29a6ca0fd.png)

## fort ensoleillement ( soleil direct ...) : MPPT et PWM travaillent ensemble

le PWM soulage le travail du MPTT avec un rendement de 100 % pour le PWM

# Montage mixte MPPT ( algorithme propriétaire ) et MPPT maison

L'algorithme perturbe et observe PO classique est local il ne fonctionne pas bien lorsqu'il y a plusieurs mppt , il y a compétition et il génère du pompage. Il faudra aussi ajouter un routeur entre autoconsommation et autonomie, en travaillant par secteur donc globalement les résultats sont excellents

# Montage avec inductance (Buck)

Pour aller plus loin, nous allons regarder les convertisseurs (Step-down converter ou Buck)

![image](https://user-images.githubusercontent.com/90700891/216953172-c5466d5e-94c0-483b-a64a-31f8c9e43d60.png)

la tension augmente fortement : 30 V pour la sortie de la self 0.03 mH sur une résistance de 670 ohms sans filtrage de sortie 

![image](https://user-images.githubusercontent.com/90700891/220694352-0247bbb5-2b7f-49e2-b709-857fa983d474.png)


Il existe des circuits pour réaliser des conversions buck

![image](https://user-images.githubusercontent.com/90700891/218255072-b9b3cda7-3cd0-46f9-bd7f-2f7cfb265144.png)

Je simule le circuit LT1243 sous LTSpice

![image](https://user-images.githubusercontent.com/90700891/218255013-c84e126d-390f-4f92-9983-f0995573b7b9.png)

LT1243 se trouve dans la librairie https://github.com/evenator/LTSpice-Libraries et le code LTSpice [ici](https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation/PWM/PWM_(Buck))

la difficulté avec les PV est qu'il faut adapter le courant de sortie à l'entrée ; les PV sont complètement dépendants de l'ensoleillement ; je vais commencer par un simple switch piloté par PWM avec une self de récupération


![image](https://user-images.githubusercontent.com/90700891/216913492-3e6680f0-a3d1-4d0d-8e92-01e5cd219734.png)

code pour essayer un PWM : 15V ou 30V ici](https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation/PWM)

code un PWM réglable de 30V à 25V avec une led de contrôle [ici](https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation/PWM/pwm-30V-led)

code pour essayer un MPPT : la tension optimale est obtenue automatiquement, ne nécessite pas de mesure de courant, le pas de convergence est réglable   [ici](https://github.com/arnaudrco/exemples/blob/main/mppt/mppt.ino)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)