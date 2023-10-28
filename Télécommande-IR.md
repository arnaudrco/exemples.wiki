Welcome to the exemples wiki!

8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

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


