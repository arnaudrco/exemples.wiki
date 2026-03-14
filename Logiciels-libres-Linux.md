8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Linux est un système à part ; il faut du temps pour comprendre les lignes de commandes ; les réussites valent le coup

# Arch

Il faut installer Arch avec une commande en ligne "archinstall" ; pour ceux qui préfére une installation graphique, EndeavourOS ; ce LINUX donne accès à une riche bibliothèque accessible par la commande "pacman"

<img width="190" height="206" alt="image" src="https://github.com/user-attachments/assets/90bfacd0-335d-44c9-91a7-accb4f746203" />

Il faut connaître les lignes de commande ; Arch Linux, simplicité de conception - selon le principe KISS.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/fb740d01-0f59-46df-9c35-ecd0737b8098" />

## librairies

Pas besoin d'ajouter des dépots sous arch. Sur le site  https://archlinux.org/ il y a les paquets officiels , tu les installes par 'pacman -Suy nom du paquet" et ceux, nombreux, dans la communauté des utilisateurs (AUR) https://aur.archlinux.org/ tu les installes par "yay -Suy nom du paquet" exemple "yay -Suy whisper.cpp-git" . Si le logiciel n'est pas dans l'AUR c'est que c'est vraiment un logiciel expérimental , en principe pas besoin d'installer à la main..

## opérations en ligne

c'est rebutant an début ; quelques commandes très efficaces

pour se promener dans les répertoires

* cd (pour explorer un répertoire)
* ls (lister les fichiers)
* lsusb (lister ce qui est brancher sur USB)

avoir des droits d'accès, editer, effacer

* sudo (avoir des droits d'accès)
* nano (editeur)
* del( effacer un fichier )

sur les fichiers

* cp (Copie les fichiers et les répertoires)
* mv (Déplace et renomme les fichiers et les répertoires)
* rm (Retire les fichiers et les répertoires)
* mkdir (Crée des répertoires)

# Regarder la TV en différé

Regarder les emissions hors direct avec Captv ; la version linux est encore en version béta ; extraire de dossier captvty-3.xxx

<img width="1033" height="516" alt="image" src="https://github.com/user-attachments/assets/ecf22f7a-0447-4fe7-ba1c-acce12f61daa" />

la version windows a été complétée par une version linux ; pour la lancer installer "mono" et lancer dans le dossier

     sudo apt install mono-complete 
     mono Captvty.exe Pacman gére les dépots avec une très grande bibliothèque d'utilisateurs AUR (Arch User Repositories) et une bonne documentation Wiki

https://v3.captvty.fr/linux

# pilote manquant

C'est la tuile : la carte WIFI est vue comme une clé USB sous linux  ; très souvent Linux trouve tout seul les pilotes ; merci à Jean-Pierre pour son aide pour ma clé 

<img width="336" height="321" alt="image" src="https://github.com/user-attachments/assets/70283934-123a-4a09-b718-892454611880" />

commentaire de JP : le dongle n’est pas encore en mode Wi-Fi, il se présente comme une petite clé USB contenant les drivers Windows . "lsusb" donne une liste contenant : ID a69c:5721 aicsemi Aic MSC qui est notre nouvelle clé

    lsusb

<img width="604" height="174" alt="image" src="https://github.com/user-attachments/assets/db9e2c93-6418-4ada-8e8d-a20d3dae5488" />

Il faut basculer du mode disque au mode Wifi ; rentrer la commande "usb_modeswitch"

    sudo usb_modeswitch -v a69c -p 5721 -K

<img width="605" height="167" alt="image" src="https://github.com/user-attachments/assets/16361efa-68a0-4e30-96c0-a6a32d573203" />

PB Driver pas dans le noyau linux , il faut l'installer à part

### Installation du pilote 

Le pilote est récupéré suivant l'adresse donnée dans l'AUR ArchLinux de [aic8800-dkms-git](https://aur.archlinux.org/pkgbase/aic8800-dkms-git)

    sudo apt update
    sudo apt install git dkms build-essential linux-headers-$(uname -r)
    git clone https://github.com/a5a5aa555oo/aic8800
    cd aic8800
    make
    make install

Puis installer le driver dans linux  : modprobe  aic8800_fdrv

le driver doit être installé : on le vérifie en faisant  un `lsmod |grep aic` ou `ip a` (on doit voir une nouvelle carte wifi )  `dmesg |grep -i aic`

On peut alors se connecter en wifi comme d'habitude

Rendre cela permanent

    sudo nano /etc/udev/rules.d/aic8800.rules

- Mettre la ligne  : `ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="5721", RUN+="/usr/sbin/usb_modeswitch -K -v a69c -p 5721`
- reboot

La clé ne doit plus apparaître comme un periph de stockage au démarrage : un `lsusb`  donne : ID a69c:88dc AIRSemi AIC8800DC. Linux doit avoir chargé les driver AIC `lsmod |grep aic`. Ouf !

<img width="501" height="68" alt="image" src="https://github.com/user-attachments/assets/2a8b4409-9165-4cf2-bcbd-9dbd08dc9aa1" />


# [Saisie vocale](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC#saisie-vocale) 

## [Saisie vocale](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC#saisie-vocale) sous Arch Linux

Whisper sous Arch Linux ; résultat impressionnant

<img width="335" height="180" alt="image" src="https://github.com/user-attachments/assets/b600f24b-e3c4-4deb-b2a6-c23a90a7c3cc" />

Plus difficile que les autres Linux mais Archlinux est une version très stable ; c'est une autre façon d'installer la reconnaissance vocale

<img width="491" height="306" alt="image" src="https://github.com/user-attachments/assets/9360a167-4220-473e-bc99-5fcf5ec5ee95" />

### une riche bibliothèque

Pacman gère les dépôts avec une très grande bibliothèque d'utilisateurs AUR (Arch User Repositories) et une bonne documentation Wiki

    yay -S whisper.cpp

Des sites de dépots sont à ajouter ; "yet another whisper" marche bien ; pour le modèle ( 1 Go environ ) télécharger 

    yay -Sy whisper.cpp-model-large-v3-q5_0

Il faut appuyer plusieurs fois sur retour ou OK  https://aur.archlinux.org/packages/whisper.cpp-model-large-v3-q5_0

1. Installation
    - Si tu n'as pas installé whisper.cpp, installe-le via l'AUR (comme précédemment) ou compile-le depuis les sources.

2. Télécharge un modèle
    - Exemple avec le modèle large :
3. Lance la transcription
    - Utilise un fichier audio (ex : audio.mp3) :
- Options :
    - -m : modèle utilisé
    - -f : fichier audio

