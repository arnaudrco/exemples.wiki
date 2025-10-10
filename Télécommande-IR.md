Welcome to the exemples wiki!

8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/)  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Jouets à réparer

Avec un jouet ancien qui ne fonctionne plus, une vieille télécommande et une diode réceptrice IR de récupération, j'ai fabriqué un tout nouveau tractopelle. Vous n'avez pas besoin d'acheter beaucoup de matériel et le montage est très économique

# télécommande de jouets

Réparation de télécommandes IR pour jouets et matériel électronique . Le protocole de certains jouets ( train Lidl à droite) n'est pas toujours standard.Nous allons trouver une solution

![image](https://user-images.githubusercontent.com/90700891/216776080-6678df37-c23d-4c21-8be8-da1d113c212a.png)

Sur arduino, nous utilisons la bibliothèque IRremote en prenant dans exemples>IRremote>ReceiveDemo

Pour un code identifié, le logiciel donne un numéro de commande pour chaque touche reconnue ; 0x45 est la touche arrêt

Protocol=NEC Address=0x0 Command=0x45 Repeat gap=40450us

Pour un code non identifié

Protocol=UNKNOWN Hash=0x0 17 bits (incl. gap and start) received
Received noise or an unknown (or not yet enabled) protocol
rawData[34]: 
 -1456300
 +3250,-1000
 +2150,-1050 +1050,-1050 +1050,-1000 +1100,-1050
 +1050,-1050 +1050,-1050 +2150,-1000 +2100,-1100
 +1000,-1100 +2100,-1050 +2100,-1050 +2100,-1050
 +2100,-1100 +2100,-1050 +1050,-1050 +1050
Sum: 45350

Nous avons réussi à lire les commandes avec un simple esp ; code disponible dans le [répertoire ](https://github.com/arnaudrco/exemples/upload/main/Telecommande-IR-servomoteur)

# ajout d'une télécommande sur un jouet ancien

un ancien tractopelle a été refait pour ajouter une télécommande

![image](https://user-images.githubusercontent.com/90700891/219661382-f9b0b59a-ac05-4efc-9982-6665bdc527df.png)

L'intérieur du jouet filoguide avant remise a neuf : les fils de commande sont bien emmêlés !

![image](https://user-images.githubusercontent.com/90700891/220871887-719893bd-6365-409c-a8d9-3a9da1d97c36.png)

Nous utilisons des amplis pour les moteurs du tractopelle : voici le circuit utilisé qui peut commander 2 moteurs (l9110) à moins de 1 €. Il est suffisamment petit pour se monter dans les côtés du bloc principal

![image](https://user-images.githubusercontent.com/90700891/220872418-7c196410-7757-49cc-84e3-3df45f21d039.png)

nous avons récupéré une diode IR sur un ancien lecteur TNT obsolete 

![image](https://user-images.githubusercontent.com/90700891/219610832-da5627bc-fd03-46a0-8421-5829079ab502.png)

Il existe des modules dans le commerce

![image](https://user-images.githubusercontent.com/90700891/219612617-ac9d3d65-20ab-4579-9423-1c8191d24c12.png)

il faut relever les codes pour l'adapter à sa propre télécommande ; intégration du récepteur et intégration de 2 télécommandes pour jouer à 2 enfants [ici](https://github.com/arnaudrco/exemples/blob/main/Telecommande-IR-servomoteur/IR-esp-mp3-board-sleep/IR-esp-mp3-board-sleep.ino)

![image](https://user-images.githubusercontent.com/90700891/219606784-119ed4e3-eb8e-492f-ab25-80c07f6a8358.png)

voila le nouveau conducteur installé dans la cabine ; les 2 modules et un esp ( esp8266 mini D1) n'ont coûté que quelques euros

![image](https://user-images.githubusercontent.com/90700891/219876455-45dfa085-398c-4d17-b690-7798f3dbb1b1.png)

voir aussi [Télécommandes esp](https://github.com/anumby-source/developpement-voiture/wiki/T%C3%A9l%C3%A9commande-esp%E2%80%90now)

1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)

Les autres ateliers du Proto 204 [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)


[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)






