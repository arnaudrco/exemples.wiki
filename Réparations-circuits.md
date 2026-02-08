8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# Plaque à dessouder

<img width="509" height="480" alt="image" src="https://github.com/user-attachments/assets/869af103-2f67-45fe-b1cf-b3b31dff20f4" />


# Panne par effet pop corn

L'humidité abime les composants ; niveaux MSL 

* 1 : Durée de vie illimitée au sol à ≤30°C/85% RH. Pas d'emballage sec nécessaire.
* 2 : Un an de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis si cette durée est dépassée.
MSL 2a : 4 semaines de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis si cette durée est dépassée.
MSL 3 : 168 heures de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis.
MSL 4 : 72 heures de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis.
MSL 5 : 48 heures de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis.
MSL 5a : 24 heures de durée de vie au sol à ≤30°C/60% RH. Emballage sec requis.
MSL 6 : Cuisson obligatoire avant utilisation. Emballage sec requis.


J'ai soudé un paquet de composants avec différentes classifications MSL, et en général, sauf si c'est quelque chose qui doit être cuit avant le montage, c'est pas un gros problème.

Y'a deux types de "popcorning". Le plus courant, celui que la plupart des gens rencontrent, n'est pas dû à une expansion due à l'humidité — c'est causé par trop de chaleur qui brûle littéralement les couches du substrat de la carte ou du composant, les faisant se dilater/contracter rapidement et se délaminer.

L'autre type de "popcorning" est spécifique à l'humidité. C'est là que les classifications IPC MSL entrent en jeu. Sauf indication contraire, la plupart des composants peuvent être soudés et nettoyés à l'alcool sans avoir besoin d'être cuits avant le montage.


Les principales raisons de Effet popcorn PCB ou la délamination sont les deux catégories suivantes : la première est l'absorption de la carte, l'autre est α2/z-CTE trop grand, et l'absorption de la carte causée par l'éclatement de la carte représente 70% des défauts.

D'autres raisons telles que la croissance et la contraction inégales de la structure du PCB, le déséquilibre entre le froid et la chaleur, les blessures de processus et le mauvais noircissement. Bien que nous ne puissions pas exclure cette possibilité, le ratio n'est pas trop élevé.


<img width="563" height="420" alt="image" src="https://github.com/user-attachments/assets/f6f477b7-0295-41b5-9b13-37959fdf5b97" />

https://www.mainpcba.com/fr/ce-qui-peut-causer-leffet-popcorn-et-comment-leviter/

# Trouver la panne 

Trouver la panne d'un circuit complexe peut faire peur : beaucoup commencent en arrivant découragés. Je n'ai pas de solutions simples à proposer : il faut être curieux de tout ; lire beaucoup ; tenter l'aventure aussi !

article https://www.repaircafe-orsay.org/micro-circuits/

Lecture d'un composant avec microscope

<img width="284" height="349" alt="image" src="https://github.com/user-attachments/assets/0c93a327-f7ac-4e2c-a45e-92a5cc2a98b6" />


Pour la réparation des cartes

    Repérer les circuits intégrés
    rechercher sur internet les schémas associés
    les schémas sont souvent très similaires

En suivant le schéma, cela m'a aidé à réparer 

# Circuit TV 

<img width="500" height="308" alt="image" src="https://github.com/user-attachments/assets/b77719d4-aa21-4d7d-996c-dcb2dc535d4f" />

L'alimentation à résonance 17pw20 se trouve sur internet. Une partie du schéma

<img width="266" height="308" alt="image" src="https://github.com/user-attachments/assets/4b9e17ee-129a-411c-b443-31e3d6539973" />

Lire [réparation-de-téléviseurs](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager#r%C3%A9paration-de-t%C3%A9l%C3%A9viseurs)



# micro soudure

Le circuit est très fragile : un court circuit suffit ; changement du circuit B628 d'un convertisseur de tension

Cela paraissait impossible ; j'ai testé de nombreux circuits d'alimentation à découpage ; souvent la panne est dans un micro circuit soudé en surface miniaturisé à l'extrême. Nous nous sommes entraînés sur des convertisseurs de tension 

### réparation de Fred

avec un peu de tresse à dessouder, un fer chauffé à 500° à panne très fine cela marche 

<img width="718" height="485" alt="image" src="https://github.com/user-attachments/assets/1b9e61b7-9d90-44fe-8cb9-58b0411bde2f" />

Les circuits intégrés sont vendus en bandes ; ici mes régulateurs de tension 3.3 V

<img width="1150" height="611" alt="image" src="https://github.com/user-attachments/assets/95ae5f6f-27c7-4c38-ad5b-32d19df67448" />


[Convertisseur-de-tension](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)

# références

1. [Simulation](https://github.com/arnaudrco/exemples/wiki/Simulation-LTspice)
1. [Développements de code CROUS en micro python](https://github.com/arnaudrco/CROUS-micro-python/wiki)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
* [Math](https://github.com/anumby-source/jouets/wiki/Math)
* [Rust](https://github.com/anumby-source/jouets/wiki/Rust)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
* [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
* [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
* [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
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

1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)