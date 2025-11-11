8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Comment réaliser un serveur pour faire tourner un jeu ? J'avais déjà réalisé un [Répéteur WiFi programmé en Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python). Le serveur a été créé par Arthur d'Aix pour faire tourner le jeu [escape game](https://github.com/arnaudrco/exemples/wiki/Escape-Game) en python sur un raspberry pi 5

code [ICI](https://github.com/arnaudrco/exemples/blob/main/escape/escape_game.py)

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

Contenu :

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

Activer et recharger :

sudo ln -s /etc/nginx/sites-available/escape_game /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

## (Optionnel) Démarrage automatique au boot
Créer le service :

    sudo nano /etc/systemd/system/escape_game.service

[Unit]
Description=Escape Game Flask App
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/escape-game
ExecStart=/home/pi/escape-game/venv/bin/gunicorn -w 1 -b 127.0.0.1:5000 escape_game:app

[Install]
WantedBy=multi-user.target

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