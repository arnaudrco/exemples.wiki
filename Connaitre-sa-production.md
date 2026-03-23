8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication  [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki)micro-python [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog ateliers numériques 


# [Connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)

Bien connaître sa consommation est une première étape pour mieux consommer. 

# Connaître sa production

Le code a été écrit par IA  ; c'est une bonne illustration de l'utilisation des données sous forme JSON : il récupére les informations par le réseau internet et les envoie sur un afficheur : très pratique plitot que de la retrouver sur une prise cachée derriere un meuble

## avec TASMOTA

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

[CODE](https://github.com/arnaudrco/exemples/tree/main/powr316)

## dialogue avec notre prise

la prise est connectée à l'adresse 192.168.1.174 ; en tapant sur un navigateur en donnant l'adresse de ma prise connectée

    192.168.1.174/cm?cmnd=STATUS%208

j'obtiens le résultat

<img width="516" height="367" alt="image" src="https://github.com/user-attachments/assets/7a28bc37-7b78-43d2-ae7e-0fda1b0a6751" />

Le code interprète les données "JSON" pour les afficher sur l'écran OLED

{
  "StatusSNS": {
    "Time": "2026-03-22T17:05:13",
    "ENERGY": {
      "TotalStartTime": "2026-03-21T23:08:15",
      "Total": 0.355,
      "Yesterday": 0,
      "Today": 0.355,
      "Power": 27,
      "ApparentPower": 36,
      "ReactivePower": 24,
      "Factor": 0.75,
      "Voltage": 239,
      "Current": 0.152
    }
  }
}

# Affichage personnalisé

<img width="723" height="480" alt="image" src="https://github.com/user-attachments/assets/a83a638f-4d87-4e7b-b679-60b156a332fb" />


Connaître sa production avec un panneau solaire ? visualisation des variations par pas de 5 minutes ; suivez le guide avec Franco

<img width="874" height="580" alt="image" src="https://github.com/user-attachments/assets/f438a85d-53dc-43fc-b3bf-28aa9a11c181" />

## Affichage de l'historique

<img width="606" height="247" alt="image" src="https://github.com/user-attachments/assets/a97c819a-99b7-47e8-b252-f15b5109770b" />

Pourquoi ne pas écrire sa propre interface avec une prise connectée BK7231N 

<img width="479" height="456" alt="image" src="https://github.com/user-attachments/assets/3fe7934d-ff40-4afe-aa7e-457866f0e551" />

l'interface TUYA d'origine n'est pas pratique ; Franco a reprogrammé la prise 

https://github.com/openshwprojects/OpenBK7231T_App

 OpenBK7231T_App puis dans la partie Introduction choisir BK7231N.
Prise reprogrammée avec BK231GUIflashtool + serveur avec une carte esp32 

## lecture des informations

<img width="321" height="603" alt="image" src="https://github.com/user-attachments/assets/8120efb9-e769-46cc-ab96-83bc2f9775d7" />

une premiere interface

<img width="800" height="534" alt="image" src="https://github.com/user-attachments/assets/ce24f2ad-69ff-4122-8a56-451a3952322e" />

# guide

Guide Express : Dashboard solaire sur ESP32
1️⃣ Préparer l’ESP32

Connecte ton ESP32 à ton PC.

Installe Thonny ou ampy / rshell / WebREPL pour transférer les fichiers.

Assure-toi que MicroPython est installé sur l’ESP32.

2️⃣ Fichiers à mettre sur l’ESP32

main.py → le code principal que je t’ai donné, avec lecture de la prise, calcul pic solaire et serveur web.

dashboard.html → le fichier HTML complet, avec graphique et affichage des données live.

Transfère-les à la racine de l’ESP32.

3️⃣ Modifier les paramètres réseau

Dans main.py, adapte :

ESP32_IP = "192.168.1.101"   # IP fixe souhaitée pour l'ESP32
NETMASK   = "255.255.255.0"
GATEWAY   = "192.168.0.1" pour ne pas avoir d'accès vers l'extérieur
DNS       = "8.8.8.8"

Et le SSID + mot de passe WiFi :
yay -S whisper.cpp-model-large-v3-q5_0
wlan.connect("TON_SSID","TON_MDP")

=====================================================================
4️⃣ Configurer la prise

Mets l’IP fixe de ta prise dans main.py :

PRISE_IP = "192.168.1.100"

Vérifie que la prise répond à /cm?cmnd=Status 8 et /cm?cmnd=Power0.

5️⃣ Lancer le dashboard

Branche l’ESP32 sur l’alimentation.

Ouvre la console Thonny → Run main.py.

La console affiche l’IP de l’ESP32 :

✅ ESP32 connectée à l'IP: 192.168.1.101
🚀 Dashboard: http://192.168.1.101

Ouvre ton navigateur → tape l’IP → ton dashboard apparaît.

6️⃣ Fonctionnalités incluses

Boutons ON/OFF prise et LED (témoin wifi).

Graphe 24 h avec historique 5 min.

Puissance max du jour + heure exacte du pic (heure locale, hiver/été OK).

Relevé de puissance, tension, courant, puissance apparente et réactive.

Historique réinitialisé chaque jour automatiquement.

7️⃣ Astuces

Si l’heure du pic ne change pas, laisse l’ESP32 tourner quelques minutes le temps que max_power_today se mette à jour.

Vérifie que la prise est bien compatible Tasmota et répond aux commandes HTTP.

Tu peux ajuster le nombre de points du graphe en modifiant historique_5min[-72:] (72 × 5 min = 6 h).

💡 Avec ce guide, tu as tout pour lancer ton dashboard solaire fonctionnel et fiable, y compris le pic solaire en heure exacte locale, sans te soucier de l’hiver/été.

[CODE](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/main.py)

Attention, il faut introduire dans "Connexion WiFi" les identifiants

        wlan.connect("NUMERICABLE-63","xxxx")  # <-- ton SSID / mot de passe
 


[Amusez-vous à ajouter une une-lampe-connectée-LED-multicolore](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3régulateur%A9e-LED-multicolore)

1. [domotique](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [linky](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [pzem](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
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

