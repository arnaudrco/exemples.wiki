8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio pour une télécommande, [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), MESHSTATIC ou RETICULUM demandent des niveaux croissants de calcul ; j'ai testé sur des montages

<img width="688" height="490" alt="image" src="https://github.com/user-attachments/assets/4aac4af4-6d67-4091-be61-b85553e6b9f7" />

# LORA "433"

avec un petit affichage ; montage sur LORA-02 (LX1262) très économique en 433 MHz

<img width="382" height="401" alt="image" src="https://github.com/user-attachments/assets/57ee3a91-1042-48a0-9ac6-6d9c5f48e12d" />

version soudée ; pour 433 Mhz les modules sont moins faciles pour accéder au mode spi ; très compact ensuite

https://github.com/user-attachments/assets/68290c73-0ada-4fe9-8b02-d03fa0723fb4

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

## portée

| Fréquence | 433 MHz | 868 MHz |
| --- | --- | --- |
| Longueur d'onde | ~69 cm | ~35 cm |
| Atténuation en espace libre | -6 dB (meilleure) | 0 dB (référence) |
| Portée typique (SF9, 14 dBm) | 1-2 km urbain, 5-10 km ligne de vue | 0.5-1 km urbain, 2-5 km ligne de vue |
| Pénétration obstacles | Meilleure (λ plus grande) | Moyenne |
| Antenne | Plus grande (λ/4 ~17 cm) | Plus petite (λ/4 ~8.6 cm) |
| Réglementation EU | 10 mW (10 dBm) max, sans licence | 25 mW (14 dBm) max, sans licence |
| Bruit RF | Plus de bruit industriel | Généralement plus propre |

Pourquoi 433 MHz a souvent plus de portée ?
1. Moins d'atténuation : Les ondes 433 MHz traversent mieux les obstacles (murs, végétation)
2. Meilleure diffraction : Les λ plus grandes "contournent" les obstacles
3. Antenne : Une antenne 433 MHz est 2x plus grande, donc souvent plus efficace si bien conçue

Quand choisir 868 MHz ?
1. Taille : Besoin d'une antenne très compacte (<5 cm)
2. Débit | SF : Même SF, le 868 MHz est un peu plus rapide (BW équivalent)
3. Réseau dense : Plus de canaux disponibles en 868 MHz (EU)
4. Consommation : Un peu moins de courant en TX (dB perdus en ligne)

Exemple concret
- 433 MHz : Idéal pour des capteurs extérieurs, champs, compteurs, alarme anti-intrusion
- 868 MHz : Plutôt pour des objets connectés urbains, smart home, trackers, avec antenne PCB

Facteurs qui influencent plus que la fréquence
1. SF (Spreading Factor) : SF12 = 10x plus de portée que SF7
2. Antenne : Une antenne mal adaptée = -10 dB direct
3. Hauteur : 10 m de haut = +10 dB vs 1 m
4. Obstacles : Béton armé = -20 dB, forêt dense = -30 dB

## version mixte 433/868

    // Interface 1 : E220-433
    #define E220_TX_PIN   17
    #define E220_RX_PIN   18  
    #define E220_M0_PIN   4
    #define E220_M1_PIN   5
    #define E220_AUX_PIN  6

    // Interface 2 : LLCC68-868
    #define LLCC68_SCK_PIN    12
    #define LLCC68_MISO_PIN   13
    #define LLCC68_MOSI_PIN   11
    #define LLCC68_NSS_PIN    10
    #define LLCC68_RST_PIN    14
    #define LLCC68_BUSY_PIN   9
    #define LLCC68_DIO1_PIN   8

plus de fils ; les avantages sont considérables

<img width="531" height="272" alt="image" src="https://github.com/user-attachments/assets/320dbc4a-e00e-4f03-88bb-6035ee2ad49d" />

# [LORA](https://github.com/arnaudrco/exemples/wiki/LORA)

# Reticulum

Reticulum installé sur un HELTEC V2 tout prêt

<img width="376" height="422" alt="image" src="https://github.com/user-attachments/assets/c47453cf-6973-44e5-9760-9550443f5b9e" />

Reticulum s'installe aussi sur PC

    sudo apt install pipx

    pipx install rns

Il créé les commandes 

<img width="484" height="239" alt="image" src="https://github.com/user-attachments/assets/45c4a40e-01e9-4685-8850-4bf0a5080ff5" />

commande rnodeconf /dev/ttyUSB0 

<img width="629" height="409" alt="image" src="https://github.com/user-attachments/assets/eef8b174-6156-4aba-b3ac-ef6ea4042283" />

l'adresse est dans le menu préférence

<img width="319" height="550" alt="image" src="https://github.com/user-attachments/assets/42a5ebd5-ffbc-4137-8011-56b4cf20ca8b" />

## comprendre le format de message 

Reticulum utilise LXMF, un format de message léger, chiffré et routé automatiquement par Reticulum. 

Sideband est un client LXMF prêt à l’emploi.

Les messages LXMF transitent via RNode

léger et extensible (LXFM) https://github.com/markqvist/LXMF/blob/master/README.md

## RNode à monter soi même

# Meshstatic 

Pour créer un nœud physique

<img width="286" height="290" alt="image" src="https://github.com/user-attachments/assets/c2498751-2bbb-4ba2-8465-639f5844aaef" />

sur un esp32 

<img width="386" height="301" alt="image" src="https://github.com/user-attachments/assets/43a8ef6c-9dfb-4b9f-88c4-e1b4ef879040" />

à monter soi même ; cela parait simple sur le papier ; les 2 modules 

<img width="573" height="400" alt="image" src="https://github.com/user-attachments/assets/79205989-62b4-4adf-b3fb-5a7c822a5548" />

le montage demande de la soudure ; le boitier est compact 

<img width="572" height="520" alt="image" src="https://github.com/user-attachments/assets/eabfd9fb-d47b-4e10-8548-87bbee5bab74" />

après soudure ; long mais économique 

<img width="413" height="391" alt="image" src="https://github.com/user-attachments/assets/02440b7c-928f-4e81-be0d-b4d40c9a21ea" />


programmation avec ESPConnect

    https://thelastoutpostworkshop.github.io/ESPConnect/

 ESP32-C3 <------------> DX-LR30 (SX1262)

-------------------------------------------

GPIO10 ---------------> SCK (Horloge SPI)

GPIO6 <---------------- MISO (SPI)

GPIO7 ----------------> MOSI (SPI)

GPIO5 ----------------> NSS / CS (Sélection de l'esclave SPI)

GPIO20 <--------------- DIO1 (IRQ)

GPIO4 <---------------- BUSY

GPIO21 ---------------> RESET

GPIO2 ----------------> RXEN

GPIO3 ----------------> TXEN

3V3 -------------------> VCC (n’utilisez que 3.3v)

GND ------------------> GND

-----------------| DIO2 (ne pas connecter)

"Le module Lora SX1262 est couramment utilisé dans les dispositifs meshtastic. Je voulais tester meshtastic et j'ai des cartes de développement ESP32 et ESP C3. Je viens d'acheter le module Lora DX-LR30 qui est livré avec une grande antenne (pas l'antenne parfaite à la fin) mais elle est super pour tester. N'oubliez pas de sélectionner la bande de votre module et l’antenne selon votre région et les règles locales. Pour commencer, ce sera une configuration minimale afin de tester : juste le module Lora et la carte de développement microcontrôleur, pas de boutons, pas d'écran, pas de GPS, pas de capteurs. "

<img width="581" height="687" alt="image" src="https://github.com/user-attachments/assets/69b473f0-dfad-4560-a6fa-d4377419187a" />


A lire https://www.reddit.com/r/meshtastic/comments/1rijgsb/ready_to_use_firmware_to_esp32_c3_super_mini/

# durée de transmission

<img width="852" height="446" alt="image" src="https://github.com/user-attachments/assets/2667277d-8bf8-43e8-b978-b1c20a9188d2" />

    https://www.loratools.nl/#/airtime

# [LORA](https://github.com/arnaudrco/exemples/wiki/LORA)

Beaucoup de matériels séduisants sont prêt à l'emploi. Pour LORA sans doute ne pas se précipiter sur un "nœud" qui n'offre que une seule solution "mesh". L'utilisation de LORA ouvre de nouvelles possibilités : la puce faible consommation (Nordic avec bluetooth et WIFI), utilisation d'un PC ou un raspberry ... 



# LORA sur PC

utilisation d'un PC ou un raspberry avec une puce LORA en liaison série

    import serial
    ser = serial.Serial('/dev/ttyS0', 9600, timeout=1)

    def send_lora(data):
        ser.write(data.encode() + b'\n')

    def read_lora():
       return ser.readline().decode().strip()

## Exemple

    send_lora('HELLO')
    print(read_lora())

## trouver son chemin

Comment trouver son chemin dans le réseau ? il existe des logiciels comme meshtastic

### meshtastic

<img width="393" height="401" alt="image" src="https://github.com/user-attachments/assets/f257e968-ecb0-48e5-8372-d164204c2d45" />

https://meshtastic.org/docs/overview/mesh-algo/#direct-messages-using-next-hop-routing

### meshcore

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



nrf52840
# LORA avec nrf52840

## module nrf52840

<img width="404" height="316" alt="image" src="https://github.com/user-attachments/assets/83340059-a3a9-45a6-bb19-a2289ddd35cd" />

Pour l'utiliser sur Arduino

    https://adafruit.github.io/arduino-board-index/package_adafruit_index.json

Prendre la carte "Adafruit Feather nRF52840 Express"

<img width="433" height="414" alt="image" src="https://github.com/user-attachments/assets/1a856276-ecdd-4192-a181-a597347ea662" />

https://nicekeyboards.com/docs/nice-nano/getting-started/


## test

     https://client.meshtastic.org/nodes

<img width="1035" height="598" alt="image" src="https://github.com/user-attachments/assets/f5589bbf-2374-42ef-a476-31fa28a02c0a" />

# Commandes LORA

avec une interface série, j'utilise une commande "AT"

<img width="557" height="507" alt="image" src="https://github.com/user-attachments/assets/2dc8d234-c935-4dc4-9fe8-c0b99f35ac01" />

qualité de la connexion (RSSI)

La programmation des modules LORA E220 donnent plein d'informations 

1. Entrer en mode config
1. Mets M0=HIGH, M1=HIGH
2. Attends que AUX=HIGH = module prêt
3. UART à 9600 8N1 fixe, peu importe la config précédente

Tu as 1s pour envoyer la première commande après AUX=HIGH, sinon il sort du mode.

2. Format des trames hexa
Type	Trame	Réponse	Rôle
*Lecture*	C1 00 00	C1 addr_h addr_l reg0...reg5	Lit config + adresses
*Ecriture*	C0 addr_h addr_l reg0...reg5	C1 addr_h addr_l reg0...reg5	Ecrit et relit pour vérifier
*Version*	C3 C3 C3	C3=Model_H Model_L Ver_H Ver_L Feat	Version firmware
*Reset*	C4 C4 C4	rien, AUX fait HIGH-LOW-HIGH	Reset soft
addr_h + addr_l = adresse du module sur 2 octets. 00 00 = broadcast, tous les modules répondent.

3. Détail des 6 registres REG0 à REG5
Pour E220-900M30S et E220-400M30S

REG0 : UART + Débit air + Taille paquet
Bit	Valeur	Exemple
7-6	Baud: 00=9600, 01=19200, 10=38400, 11=57600	00 = 9600
5-3	AirRate: 000=2.4k, 010=9.6k, 100=38.4k, 101=62.5k	010 = SF9 BW125
2-0	SubPacket: 000=200B, 001=128B, 010=64B, 011=32B	000 = 200B
AirRate mapping exact : 
000=SF12/125, 001=SF11/125, 010=SF10/125, 011=SF9/125, 100=SF8/125, 101=SF7/125

REG1 : Canal  
Canal = (Freq_MHz - 850.125) / 1 MHz pour série 900  
Canal = (Freq_MHz - 410.125) / 1 MHz pour série 400  
Ex: 867.9 MHz → (867.9-850.125)/1 = 17.775 → 0x12 = 18 → 868.125 MHz.  
Pour 867.900000 précis tu fais 0x11 = 17 → 867.125 MHz. Le E220 va par pas de 1 MHz.

REG2 : Puissance + divers
Bit	Valeur	Exemple
7	TX mode: 0=transparent, 1=fixed	0
6	IO mode: 0=pushpull, 1=opendrain	0
5-0	TX power: 00=30dBm, 01=27dBm, 10=24dBm, 11=21dBm	11 = 21dBm
Pour 868 MHz EU, mets 11 = 21dBm max puis txp 14 côté RNode pour être légal 14dBm.

REG3 : RSSI + WOR + LBT
Bit	Valeur
7	RSSI Ambient: 0=disable, 1=enable
6	RSSI Enable: 0=disable, 1=enable
5	TX method: 0=transparent, 1=fixed point
4-3	WOR cycle: 00=500ms, 01=1000ms, 10=1500ms, 11=2000ms
2-0	LBT: 000=off, 001-111=level
REG4 : CR + Adresse
Bit	Valeur
7-6	CR: 00=4/5, 01=4/6, 10=4/7, 11=4/8
5-0	Réservé = 0
REG5 : Preamble
0x00 à 0xFF, valeur * 4 = longueur préambule. 0x0C = 12 → 48 chips.

4. Exemple complet 867.125 MHz SF9 BW125 14dBm
On veut: 9600 baud, SF9/BW125, 200B, canal 17, 21dBm, CR4/5, preamble 12

REG0 = 00 011 000 = 0x18  
REG1 = 0x11 = 17  
REG2 = 00 11 0011 = 0x33 mais 21dBm = 11 donc 0x03  
REG3 = 0x00 pas de WOR  
REG4 = 00 000000 = 0x00 CR4/5  
REG5 = 0x0C = preamble 12

Trame écriture adresse 0x0000:  
C0 00 00 18 11 03 00 00 0C

Tu envoies ça en hexa via RealTerm/Hterm. Le module répond pareil avec C1 au début si OK.

5. Sortir du mode config
Mets M0=LOW, M1=LOW pour mode normal transparent. AUX redevient HIGH quand prêt.

6. Mode transparent après config
En M0=0 M1=0, tout octet reçu sur UART est envoyé en LoRa. Tout paquet LoRa reçu sort sur UART. Pas de AT. 

Pour envoyer à une adresse fixe : M0=0 M1=1, et tu préfixes chaque paquet UART de addr_h addr_l channel.

# modules LORA

<img width="282" height="286" alt="image" src="https://github.com/user-attachments/assets/478938ea-7ac2-4340-b12f-bc8042c8dea9" />

LR03

<img width="283" height="292" alt="image" src="https://github.com/user-attachments/assets/940bf879-2b3d-40d8-83ed-0f986e6dbdbf" />

LLCC

<img width="586" height="334" alt="image" src="https://github.com/user-attachments/assets/7afb779e-17fd-4c7a-88a6-461e3e5dcb86" />

<img width="762" height="168" alt="image" src="https://github.com/user-attachments/assets/8a0e2243-3216-4194-bf0c-a02c7d638719" />

# Comprendre LORA avec reticulum 

pour transmettre un message sur LORA voir https://codeberg.org/randogoth/lora-transmit.git

    loratransmit --freq 917500000 /dev/ttyACM0 "Hello World"

Il faut régler les paramètres de transmission

<img width="651" height="240" alt="image" src="https://github.com/user-attachments/assets/6d4a30a4-5caf-4162-a445-29e5f3b7c27f" />

loramon pour écouter la bande LORA

    pipx install loramon

<img width="522" height="87" alt="image" src="https://github.com/user-attachments/assets/883833ab-7cb3-48bd-a89c-c75153bea47c" />

une fois installé

<img width="758" height="172" alt="image" src="https://github.com/user-attachments/assets/2aa724c8-9742-405a-bb89-8a35e211efc4" />

liens sur https://github.com/lorien/awesome-reticulum

https://github.com/user-attachments/assets/dcea71f7-7a1a-4265-a444-a3d5600fc14b

Réticulum est le premier estomac des ruminants et un réseau très fin de fibres et de vaisseaux ; c'est auss un réseau qui fonctionne sur n'importe quel support (LoRa, WiFi, Ethernet, radio amateur) 

<img width="331" height="359" alt="image" src="https://github.com/user-attachments/assets/40096243-70fd-467b-ae98-8dacd7fa3cfb" />

Source https://commons.wikimedia.org/wiki/File:Rough_endoplasmic_reticulum.JPG

* [références robots](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences#robots)
* [Code robot SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)
* [Code robot SJ2022 avec télécommande IR](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)

1. [socle en bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)
