8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique.

LORA meshstatic avec une puce LLCC68 et un controleur nrf52840 frugal

<img width="394" height="436" alt="image" src="https://github.com/user-attachments/assets/88e88908-dcd4-4803-9d1e-6eec7ae5e4c8" />
  

Les montages avec des modules en liaison série sont simples : 2 fils suffisent (RX et TX) mais ils ne sont pas pris en compte par des réseaux comme MESHSTATIC ; j'utilise maintenant le mode "SPI" avec au moins 3 fils comme pour les afficheurs ; amusons nous à les programmer ! 

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/7321c59b-fb94-4d58-beb5-e94490ac5ce5" />

https://www.framboise314.fr/meshtastic-demarrer-en-meshtastic/

# Meshstatic 

J'ai initialisé avec EU. Le réglage LONGFAST donne
    "radio": {
      "frequency": 869.525024414062,
      "lora_channel": 1
    },


communication entre 4 modules Meshstatic : un heltec V3, deux clones du heltec v2 et un rasberry pico 

<img width="879" height="467" alt="image" src="https://github.com/user-attachments/assets/788ee4d2-310b-465f-a88a-f1e3ef1d43b3" />


# essai Mesh à Chateauroux

<img width="443" height="128" alt="image" src="https://github.com/user-attachments/assets/b2f658b5-30cc-45f2-9d51-b9ef043a55c1" />

l'appareil est à base esp32 S3 ; je vais pouvoir communiquer !

<img width="483" height="397" alt="image" src="https://github.com/user-attachments/assets/0eeab12e-2934-42ea-b756-cff31926f9c6" />


# kits tout fait

il existe des kits (xiao avec sx 1262)

<img width="313" height="292" alt="image" src="https://github.com/user-attachments/assets/f04f29e7-5490-43a9-bbc3-040efb7b8931" />

un bouton "loader"

<img width="661" height="336" alt="image" src="https://github.com/user-attachments/assets/8192c606-2f62-4d2a-a650-7caa57c3bb25" />

le module radio est monté sur le dessus

<img width="275" height="337" alt="image" src="https://github.com/user-attachments/assets/a5ad5ad5-6ba0-45cd-a8ab-f704433c10a3" />


l'antenne livrée en standard est médiocre ;  il est vraiment miniature : moins de 2 cm de coté 

<img width="704" height="432" alt="image" src="https://github.com/user-attachments/assets/61ea804c-e3f8-4754-8ea3-9b69d93b98b2" />

https://www.seeedstudio.com/Wio-SX1262-with-XIAO-ESP32S3-p-5982.html

# Création d'un point d'accès

Gateway installé à Orsay avec un module du commerce TENSTARS économique ; pas facile de la programmer avec meshtastic directement ; mais TENSTARS est une copie de HELTEC v2 qui est encore dans la liste de matériels officiels


<img width="638" height="441" alt="image" src="https://github.com/user-attachments/assets/da90ab60-4d8a-488d-965a-60fcbb6adeef" />

## firmware

<img width="442" height="513" alt="image" src="https://github.com/user-attachments/assets/9f787e7a-6d27-478e-9bec-e2a3a0d19ecb" />


méthode avec esptool 

    esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash -z 0x0 firmware.factory.bin


[CODE](https://github.com/arnaudrco/exemples/blob/main/LORA-blink)

https://github.com/eeEUSERee/meshtastic_heltecv2

méthode plus simple en entrant l'adresse 

    https://flasher.meshtastic.org/

<img width="1224" height="635" alt="image" src="https://github.com/user-attachments/assets/32d292f7-7a65-4624-bf16-91537169ccfe" />

une fois flashé

<img width="810" height="691" alt="image" src="https://github.com/user-attachments/assets/1424fb47-1c15-458f-ba72-546398de695e" />

## reférence

<img width="607" height="379" alt="image" src="https://github.com/user-attachments/assets/ecd6041b-cb0a-4a39-bbff-2ed23cea99da" />

https://youtube.com/watch?v=MGg-b8UCYGI

pour Meshstatic, il faut rester "mainstream", prendre 868 MHz, ne pas toucher au réglage LONGFAST ; pour les noeuds la solutiuon T114 avec le processeur NRF est l'avenir ; ses impressions 3D sont proposées avec BAMBULAB  



# [LORA](https://github.com/arnaudrco/exemples/wiki/LORA)

Beaucoup de matériels séduisants sont prêt à l'emploi. Pour LORA sans doute ne pas se précipiter sur un "nœud" qui n'offre que une seule solution "mesh". L'utilisation de LORA ouvre de nouvelles possibilités : la puce faible consommation (Nordic avec bluetooth et WIFI), utilisation d'un PC ou un raspberry ... 




# trouver son chemin

Comment trouver son chemin dans le réseau ? il existe des logiciels comme meshtastic

### meshtastic

<img width="393" height="401" alt="image" src="https://github.com/user-attachments/assets/f257e968-ecb0-48e5-8372-d164204c2d45" />

https://meshtastic.org/docs/overview/mesh-algo/#direct-messages-using-next-hop-routing

### meshtastic versus [meshcore](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Meshcore)

<img width="1163" height="420" alt="image" src="https://github.com/user-attachments/assets/29413b1b-5298-4390-ae84-19c5262602b3" />

https://gaulix.fr/docs-parametrage/meshtastic-vs-meshcore/

le site gaulix propose de construire son propre module

<img width="378" height="396" alt="image" src="https://github.com/user-attachments/assets/cf5e01ef-b38f-47bf-9e6c-5cea19e3415d" />

https://gaulix.fr/gaulix-pour-les-noobs/

### version raspberry pico

<img width="557" height="344" alt="image" src="https://github.com/user-attachments/assets/fcaccdaa-3c2b-4b41-9093-46e31653e385" />

sortie sur écran 

    https://flasher.meshtastic.org/

<img width="1257" height="484" alt="image" src="https://github.com/user-attachments/assets/6e7e8e03-6454-4367-9443-b2e1ba52cb44" />

l'appareil se synchronise sur le réseau automatiquement ; avec Brave je vois la communication entre LORA Pico et LORA esp ( Heltec V2 )

    https://client.meshtastic.org/nodes

<img width="1267" height="397" alt="image" src="https://github.com/user-attachments/assets/aff93d85-d7d7-4fe0-a349-e140d584ab37" />

## test

<img width="280" height="164" alt="image" src="https://github.com/user-attachments/assets/59a95093-7cf8-4999-bd2c-968b5c875769" />

J'ai ici une version pico ; la puce SX1262 a une fonction "busy" et une gestion d'interruption "irq" : "RP2040-LoRa est une carte de développement LoRa utilisant la nouvelle génération de puce RF SX1262, offrant de meilleures performances que la série SX127X en termes de consommation d'énergie, de distance de communication et d'efficacité énergétique".

     https://client.meshtastic.org/nodes

<img width="1265" height="648" alt="image" src="https://github.com/user-attachments/assets/9fd93fbb-9ff3-44b0-9b8d-319062b003c0" />

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA)

* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Aller plus loin sur le site CROUS

* [Meshcore](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Meshcore)
* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)


