8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication  [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki)micro-python [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog ateliers numériques 

<img width="710" height="449" alt="image" src="https://github.com/user-attachments/assets/ece14daa-25b3-4965-a31d-a5b6c5aa88b9" />

Erreur. Les applications sur smartphone ne sont pas toujours disponibles ; pourquoi ne pas faire son propre suivi ? Il exist même une [version Pro](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation-pour-pro)

[CODE](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/Franco/powr.ino)


# Connaître sa production ou sa consommation

Le code a été écrit par IA  ; c'est une bonne illustration de l'utilisation des données sous forme JSON : il récupére les informations par le réseau internet et les envoie sur un afficheur : très pratique plitot que de la retrouver sur une prise cachée derriere un meuble

## anciennes prises 

 sur les ancienne prises l'accès était prévu par le constructeur (SONOFF ou MOES)

avec TASMOTA

<img width="234" height="500" alt="image" src="https://github.com/user-attachments/assets/c085ecc6-1fa6-4887-bfdb-62182bb41ff7" />

pour flasher

<img width="658" height="434" alt="image" src="https://github.com/user-attachments/assets/70bcce7e-55f2-4fc9-b032-9eef36fca4f8" />

la difficulté est d'accéder aux broches ; le logiciel est disponible ici

    https://tasmota.github.io/install/

Tasmota fonctionne très bien avec une prise sonoff powr316

<img width="371" height="487" alt="image" src="https://github.com/user-attachments/assets/bb208dd2-a1f0-437c-9ad2-17417e43a943" />

la programmation

    {"NAME":"Sonoff POWR316","GPIO":[32,0,0,0,0,576,0,0,0,224,0,0,3104,0,320,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"FLAG":0,"BASE":1}

les prises GND TX RX et VCC sont accessibles

<img width="275" height="487" alt="image" src="https://github.com/user-attachments/assets/990e58b9-8a18-4467-a503-3341d80144cd" />

le brochage utilise le circuit de mesure cse7766

<img width="165" height="387" alt="image" src="https://github.com/user-attachments/assets/b453b474-28fa-4917-9d0d-90fbfa70f631" />

https://templates.blakadder.com/sonoff_Pow.html

# Affichage à distance

Pour lire la production d'énergie sur la prise connectée ; la prise fournit plein d'information que je peux lire sur un autre contrôleur esp8266 sur un écran OLED : ici 3W en fin de journée

<img width="505" height="498" alt="image" src="https://github.com/user-attachments/assets/4bdf1b58-aa35-46b9-8120-945388ed2827" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/powr316) il recherche automatique de l'adresse IP de la prise OpenBK : pas besoin de la programmer !

# Autoconsommation

Bien connaître sa consommation est une première étape pour enisager les solutions pour mieux consommer. J'ai rédiger plusieurs pages qui regardent des solutions simples et économiques comme [une-installation-photo-voltaique](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque) pour de l'auto-consommation pendant une journée avec un peu de soleil ( flèches rouges ). 

![image](https://github.com/arnaudrco/exemples/assets/90700891/031f2b6f-a46c-4384-ab25-0bcbc8343cdf)

Les unités sur l'axe vertical sont en KWh sur le site enedis https://mon-compte-particulier.enedis.fr/suivi-de-mesures/ . Avoir sa propre installation domotique faite maison n'est pas facile ; mais connaître sa consommation est très utile : les personnes qui la suivent économisent 23 % de leur consommation selon l'ADEME. Savez vous que notre électricité est décarbonée à plus de 90 % en France ? 


* [Réalisations](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Domotique](https://github.com/arnaudrco/exemples/wiki/Domotique)


# Production d'électricité

## Production européenne

Pas facile de trouver les bonnes informations. La carte montre la production européenne sur l'année 2023 avec les flux. Les flèches indique la direction des échanges

![ElectricityMaps](https://github.com/arnaudrco/exemples/blob/main/ElectricityMaps)

Production européenne pour la journée du 2 décembre 2023 ; peu de vent ni de soleil ; la France reste très décarbonée

![image](https://github.com/arnaudrco/exemples/assets/90700891/fec68d5f-2d84-4523-8f96-ace8faf4c7be)

Nous avons pour la France le détail 

![image](https://github.com/arnaudrco/exemples/assets/90700891/78667544-f553-4318-b096-8528712a527c)

Pour l'Allemagne, l'énergie est très carbonée

![image](https://github.com/arnaudrco/exemples/assets/90700891/46d444cf-5174-43f7-a4da-004bafe07ab5)

### références

https://app.electricitymaps.com/zone/FR 

## Production France

Il est possible d'avoir la production en temps réel sur https://www.rte-france.com/eco2mix/la-production-delectricite-par-filiere#

![image](https://github.com/arnaudrco/exemples/assets/90700891/430c1cb4-5fe8-4b5b-96c2-19555adb26a7)

Sur l'année 2023 

![image](https://github.com/arnaudrco/exemples/assets/90700891/24ce07b2-1e28-4bf2-b1e2-bbc8b2d5eb23)

source https://www.statistiques.developpement-durable.gouv.fr/chiffres-cles-de-lenergie-edition-2022-0

![image](https://github.com/arnaudrco/exemples/assets/90700891/3bf6099a-58a4-4eef-b5cc-e32214dfc513)

La consommation globale d'énergie est peu décarbonée (53 % ). Par contre, la production d'électricité en France est décarbonée à plus de 90% : l'électrique est vertueux pour le climat en France !

![image](https://github.com/arnaudrco/exemples/assets/90700891/532dd0f6-16ac-4022-86c3-750e7f428f03)


# Consommation d'une chaudière à gaz

nous pouvons réduire la consommation d'une chaudière à gaz en ajoutant un régulateur de température s'il n'existe pas dans votre appartement en location ou votre maison : Chloé a Chateauroux a constaté une réduction de 25% de sa consommation simplement en ajoutant ce régulateur
![image](https://user-images.githubusercontent.com/90700891/222953526-ab623b8c-bdf7-48b3-91c1-56512270c89c.png)

# Relevé Enedis

Une façon rapide de connaître sa consommation est d'activer le relevé Enedis par heure ; nous avons alors une vue globale de la consommation des appareils les plus gourmands : ici, pour cette période de début mars 2023, le chauffage électrique qui s'allume le matin 7h et le soir ; un simple panneau solaire branché sur un onduleur va faire baisser la consommation ; la consommation devient négative à partie de 10h : j'ai ajouté l'allumage du chauffe eau pour reconsommer ; trop de soleil !

![image](https://user-images.githubusercontent.com/90700891/222364118-3ee324e9-aa0a-40b4-b4ff-cd62c0dc301a.png)

Un exemple simple pour mieux contrôler sa consommation : un module sonoff installé sur un vieux radiateur "grille-pain" pour relever sa consommation et contrôler les horaires de mise en marche ( en bas à droite de la photo )

![image](https://user-images.githubusercontent.com/90700891/216160754-cc19adad-bb9b-469f-819b-e3bf630e82f0.png)

Mieux connaître sa consommation électrique donne l’occasion de savoir comment faire des économies d'énergie!

![home-energie](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/home-energie.png)

https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation

# Capteur OWL

Le site  [cachem](https://www.cachem.fr/domoticz-owl-cm-180-consommation-electrique-temps-reel/) et [anumby](https://www.anumby.org/projet-compteur-de-consommation-electrique-portable/) donnent des photos et des explications  

![kit](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/kit-owl.png)

Nous allons regarder comment monter le capteur du kit de montage 

## Montage OWL au niveau du tableau électrique

nous avons installé le capteur sur le fil marron du tableau électrique en prenant bien soin de couper le courant 

![home-disjoncteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/instal-compteur.png)

## Montage OWL au niveau du disjoncteur

nous avons installé le capteur sur le fil noir du tableau électrique en prenant bien soin de couper le courant 

![home-disjoncteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/install-disjoncteur.png)

# Capteur LINKY

Nous avons 2 fils L1 et L2 disponibles sur le bornier LINKY

![bornier](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/bornier.png)

Vous pouvez vous amuser à [relever-sa-comsommation-LINKY-avec-un-simple-esp](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)

# Serveur Home Assistant

Le serveur a été installé sur un raspberry pi 4 avec 2 Go de RAM en suivant [installation](https://www.home-assistant.io/installation/raspberrypi) . Si vous voulez vous amuser à l'utiliser en mode ligne en connectant un écran sur la prise micro HDMI du pi le login est "root" sans mot de passe  

![pi4](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/pi4.png)

Une autre version  raspberry pi 4 avec les cartes amovibles "cm4" est possible avec seulement 1Go de mémoire. Ce module pi4 est très sobre en énergie et utilise environ 2 Watts. En prenant une version eMMC vous n'avez même pas besoin de prendre une carte SD et le démarrage est foudroyant !

![cm4](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/cm4.png)

l'installation est automatique en prenant la carte SD toute préparée ; l'installation en ligne de commande avec raspbian-config ou orangepi-config est possible mais fastidieuse


![home-energie](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/hass.png)

# Serveur Domoticz

Le serveur a été installé sur un orange pi avec 512 Mo de RAM en suivant [installation](https://www.sigmdel.ca/michel/ha/opi/domopiz_01_fr.html#Domoticz_Settings) .

![orange](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/orange.png)

L'installation avec une seule ligne de commande "curl -sSL install.domoticz.com | sudo bash" est automatisée et décrite par https://www.sigmdel.ca/michel/ha/opi/domopiz_01_fr.html#Install_Domoticz

Maintenant, vous pouvez vous amuser à réaliser un boîtier en 3D ou un socle en bois

![pione](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/pione.png)

## lecture de la consommation électrique

la consommation électrique est détaillée

![consommation](https://github.com/arnaudrco/exemples/blob/main/consommation.png)

## onglet sur les capteurs reliés au serveur 

![mesure](https://github.com/arnaudrco/exemples/blob/main/mesure.png)

## affichage de la meteo

![meteo](https://github.com/arnaudrco/exemples/blob/main/meteo.png)

Merci à Frédéric et Julio d'Anumby pour leur aide et les copies d'écran

[Amusez-vous à ajouter une une-lampe-connectée-LED-multicolore](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3régulateur%A9e-LED-multicolore)


Pages connexes :
1. [Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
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
