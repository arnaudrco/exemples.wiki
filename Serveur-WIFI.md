8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# [répéteur](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi)

# serveur pour faire tourner un escape game

Comment réaliser un serveur pour faire tourner un jeu ? J'avais déjà réalisé un [Répéteur WiFi programmé en Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python). Le serveur a été créé par Arthur d'Aix pour faire tourner le jeu [escape game](https://github.com/arnaudrco/exemples/wiki/Escape-Game) en python sur un raspberry pi 5

Le serveur a été créé avec l'aide de l'[intelligence-artificielle](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle) 

code [ICI](https://github.com/arnaudrco/exemples/blob/main/escape/escape_game.py) explications [ICI](https://github.com/arnaudrco/exemples/tree/main/escape)

<img width="184" height="182" alt="image" src="https://github.com/user-attachments/assets/26e36f54-be57-429b-8f45-7f913044257e" />



# Installation du site (sans HTTPS)
## Installer les dépendances système

    sudo apt update
    sudo apt install python3 python3-venv nginx -y

## Récupérer le projet

    git clone https://gitlab.com/x/escape-game.git
    cd escape-game

## Créer l’environnement Python

    python3 -m venv venv
    source venv/bin/activate
    pip install flask gunicorn

## Tester l’application en local

    python escape_game.py

## Lancer en mode production avec Gunicorn

    gunicorn -w 1 -b 127.0.0.1:5000 escape_game:app

## Configurer Nginx (reverse proxy)

Créer la config :

    sudo nano /etc/nginx/sites-available/escape_game

<img width="421" height="207" alt="image" src="https://github.com/user-attachments/assets/ba023e94-4c44-4f9c-b37a-9d1fc94e2a13" />


Activer et recharger :

    sudo ln -s /etc/nginx/sites-available/escape_game /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl reload nginx

## (Optionnel) Démarrage automatique au boot
Créer le service :

    sudo nano /etc/systemd/system/escape_game.service

<img width="840" height="255" alt="image" src="https://github.com/user-attachments/assets/33eefa54-f7d0-4a44-853e-105c5abb8c5f" />

Activer :

    sudo systemctl enable --now escape_game

# Logiciel en python

le jeu consiste à associer des villes avec un code secret

VILLES = [
    {"nom": "Viroflay", "mdp": "eiffel", "chiffre": "I"},
    {"nom": "Agon-Coutainville", "mdp": "fourviere", "chiffre": "L"},
    {"nom": "Aix-en-Provence", "mdp": "vieuxport", "chiffre": "9"},
    {"nom": "Gradignan", "mdp": "vin", "chiffre": "7"},
    {"nom": "Gardanne", "mdp": "violette", "chiffre": "O"},
    {"nom": "Stuttgart", "mdp": "promenade", "chiffre": "3"},
    {"nom": "Wageningen", "mdp": "elephant", "chiffre": "V"},
    {"nom": "Hossegor", "mdp": "friterie", "chiffre": "1"},
    {"nom": "Kourou", "mdp": "cathedrale", "chiffre": "E"},
    {"nom": "Montpellier", "mdp": "moutarde", "chiffre": "0"},
    {"nom": "Pessac", "mdp": "alpes", "chiffre": "U"},
]

1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Générateur-de-signaux](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateur-de-signaux)
1. [Convertisseur-de-tension-:-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
1. [Math](https://github.com/anumby-source/jouets/wiki/Math)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)