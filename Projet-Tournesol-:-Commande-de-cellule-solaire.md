8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 


Sommaire:
* [Réalisations](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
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
# Commande 1 axe d'une cellule solaire

![image](https://user-images.githubusercontent.com/90700891/204147954-c81c61b2-2112-432c-bebf-6544a38f96a2.png)

Code disponible [ici](https://github.com/anumby-source/jouets/blob/main/tournesol-avec-pas-a-pas/tournesol-avec-pas-a-pas.ino)

# Commande 1 axe avec 2 cellules solaires

Nous utilisons 2 cellules solaires tête bêche pour avoir un tournesol commandé par un servomoteur

Tournesol avec moteur pas à pas et 2 cellules de 0.5 Volts

placer la cellule entre A6 et la masse (GND)
le moteur pas à pas effectue 3 itérations
le maximum d'ensoleillement est trouvé pour chaque itération
il avance d'un quart de tour, avance ou recule si le maximum est respectivement au dessus ou en dessous du seuil

![image](https://user-images.githubusercontent.com/90700891/204148132-49a8d0fa-d072-49d0-91e6-4c44bc00f2fa.png)

Code disponible [ici](https://github.com/anumby-source/jouets/tree/main/tournesol-avec-servomoteur)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)