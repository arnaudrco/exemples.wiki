8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) et [anumby](https://www.anumby.org/lanumby-anime-une-seance-robotik-a-lespace-jeunesse/)

# déblocage d'un téléphone Android

Cela me désespère de jeter un téléphone parce que la version Android doit être maintenant la "version 17 ou plus" pour faire tourner une nouvelle application ; c'est possible de sortir d'Android !

<img width="214" height="134" alt="image" src="https://github.com/user-attachments/assets/e12dafc9-53e2-4270-8414-ac755bcbd693" />

Franco a réparé un téléphone Android ancien ; c'est possible avec FastBoot ou MiFlash ; MiFlash 2018 installe une ROM Fastboot sur un téléphone Xiaomi ou Redmi 

<img width="400" height="667" alt="image" src="https://github.com/user-attachments/assets/4d8625ad-1bdd-4ce3-8d5d-ce8daf75c769" />


Les téléphones et les tablettes "intelligentes" ne sont pas maintenus longtemps ; c'était le cas de mon ASUS "MAX" ; essayons la version Android de [lineageOS](https://wiki.lineageos.org/devices/)

<img width="590" height="212" alt="image" src="https://github.com/user-attachments/assets/adfc8aa1-978a-41b0-8ed5-d9e53de79616" />

Je suis bloqué par le fabricant ; il a "décommissionné" en 2023 le serveur fournissant l'application officielle ; je conseille donc de "débloquer" tant que le fabricant l'autorise son téléphone  

A la commande "fastboot flashing unlock" il répond :
* FAILED (remote: 'oem unlock is not allowed')


## outils d'installation

Le PC doit avoir adb et fastboot ; instructions [ICI](https://wiki.lineageos.org/adb_fastboot_guide.html#installing-adb-and-fastboot).

<img width="572" height="228" alt="image" src="https://github.com/user-attachments/assets/d4f30024-538b-46d0-802f-9dccc31a4e5b" />

sur le PC, je lance adb 

    adb -d reboot bootloader

error: no devices found

il faut passer en mode développeur 

<img width="649" height="56" alt="image" src="https://github.com/user-attachments/assets/f6a29d4c-89e1-4667-aea2-6a2bd1f80d8f" />

je tape plusieurs fois sur le numéro de version

<img width="384" height="357" alt="image" src="https://github.com/user-attachments/assets/8a892f65-4f8e-4d96-8761-c68b96f932f2" />

Ce n'est pas fini : un nouveau menu "développeur" apparait ; j'autorise le déboggage USB

remplacer nano par votre nom d'utilisateur

    sudo usermod -aG plugdev nano

### [ROM](https://www.xda-developers.com/tag/custom-rom/)

<img width="577" height="237" alt="image" src="https://github.com/user-attachments/assets/397e00e5-31a0-47dc-adcf-06e399d8bb9c" />


https://www.xda-developers.com/tag/custom-rom/

https://sourceforge.net/projects/razadroidproject/files/X00P/lineageos/

### [déverrouillage](https://source.android.com/docs/setup/test/running?hl=fr) 

    fastboot flashing unlock
* FAILED (remote: 'oem unlock is not allowed')
* fastboot: error: Command failed


     fastboot flashall -w
* --------------------------------------------
* Bootloader Version...: ZB555KL-20200619
* Baseband Version.....: 
* Serial Number........: JBAXKN037979GDX
* --------------------------------------------
* fastboot: error: ANDROID_PRODUCT_OUT not set

<img width="742" height="500" alt="image" src="https://github.com/user-attachments/assets/4343ab38-cecd-4378-99e4-6b0cb0c49e90" />

# Expérience en cours 

passer à un système complètement Linux sur un téléphone Android

Utilisation du mode EDL (Emergency Download ) pour flasher LineageOS avec un câble spécial

<img width="319" height="173" alt="image" src="https://github.com/user-attachments/assets/eae87799-1f47-47a0-ae92-ee9b5ddb527e" />

[debloquer-telephone-brique](https://drfone.wondershare.fr/google-frp-unlock/edl-mode-debloquer-telephone-brique.html)

<img width="663" height="378" alt="image" src="https://github.com/user-attachments/assets/ca10e390-9413-4a96-924e-a6ef65d016ac" />

en anglais

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/1dbf457b-e841-43ac-9f66-8cf6dc1ed762" />

https://www.thecustomdroid.com/rog-phone-2-unbrick-guide/

# Liens

* [réparer un telephone-portable](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
1. [Fresque](https://github.com/arnaudrco/visio/wiki/Fresque)
1. [Changer-les-usages](https://github.com/arnaudrco/visio/wiki/Changer-les-usages)
1. [Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
1. [Status de l'association](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
1. [Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
1. [Tiers Lieu 2020](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
1. [Zéro déchet 2021](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)
1. [Visio OTOMAT 2021-2022](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Low-Tech 2023](https://github.com/arnaudrco/visio/wiki/Low-Tech)
1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [changer-les-usages](https://github.com/arnaudrco/visio/wiki/CLIMAT#changer-les-usages)
1. [Repair Café à Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
1. [Olympiade et appels à projets](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
*   [Video](https://github.com/arnaudrco/visio/wiki/Video)
*  [Mode-d'emploi-pour-ajouter-des-animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
*  [Mode-d'emploi-pour-ajouter-des-articles](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-articles)

Pour aller plus loin sur les [ateliers](https://github.com/arnaudrco/exemples/wiki/Proto-204) 