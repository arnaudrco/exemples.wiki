8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Linux est un système à part ; il faut du temps pour comprendre les lignes de commandes ; les réussites valent le coup



# pilote manquant

C'est la tuile : la carte WIFI est vue comme une clé USB sous linux  ; très souvent Linux trouve tout seul les pilotes ; merci à Jean-Pierre pour son aide pour ma clé 

<img width="336" height="321" alt="image" src="https://github.com/user-attachments/assets/70283934-123a-4a09-b718-892454611880" />

commentaire de JP : le dongle n’est pas encore en mode Wi-Fi, il se présente comme une petite clé USB contenant les drivers Windows . "lsusb" donne une liste contenant : ID a69c:5721 aicsemi Aic MSC qui est notre nouvelle clé

    lsusb

<img width="604" height="172" alt="image" src="https://github.com/user-attachments/assets/78c01fa0-aa78-4fd2-bda6-6f616a5cd48c" />

Il faut basculer du mode disque au mode Wifi ; rentrer la commande "usb_modeswitch"

    sudo usb_modeswitch -v a69c -p 5721 -K

<img width="605" height="167" alt="image" src="https://github.com/user-attachments/assets/16361efa-68a0-4e30-96c0-a6a32d573203" />

PB Driver pas dans le noyau linux , il faut l'installer à part

### Installation du pilote 

Le pilote est récupéré suivant l'adresse donnée dans l'AUR ArchLinux de [aic8800-dkms-git](https://aur.archlinux.org/pkgbase/aic8800-dkms-git)

    sudo apt update
    sudo apt install git dkms build-essential linux-headers-$(uname -r)
    git clone https://github.com/a5a5aa555oo/aic8800
    cd aic8800`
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

