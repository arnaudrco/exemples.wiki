8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# Processeur faible consommation

<img width="472" height="308" alt="image" src="https://github.com/user-attachments/assets/8b69cc38-6866-4a79-adc5-a326b08bb1e6" />

la documentation commerciale est mauvaise 

https://wiki.icbbuy.com/doku.php?id=developmentboard:nrf52840

MESH avec écran OLED 

les modules gérent un bluetooth économe en énergie (BLE) : ils dialoguent en réseau ; avec une radio LORA ils dialoguent en meshtastic 

<img width="581" height="402" alt="image" src="https://github.com/user-attachments/assets/accff314-ca4a-4547-be26-e05ad0529112" />

https://adrelien.com/meshtastic-diy-how-to-build-your-own-meshtastic-node-nrf52840-lora-radio/

    LoRa Module Pin: MISO -> nRF52 Pin: P0.02
    LoRa Module Pin: MOSI -> nRF52 Pin: P1.15
    LoRa Module Pin: SCK -> nRF52 Pin: P1.11
    LoRa Module Pin: NSS -> nRF52 Pin: P1.13
    LoRa Module Pin: DIO0 -> nRF52 Pin: P0.29
    LoRa Module Pin: DIO1 -> nRF52 Pin: P0.10
    LoRa Module Pin: RESET -> nRF52 Pin: P0.09

## installation Meshtastic

    Visit the Meshtastic web flasher
    Select "NRF52 Pro-micro DIY variant" from the list
    Download the UF2 file
    Put your node in DFU mode again
    Drag and drop the downloaded UF2 file onto the drive
    Wait for the device to restart (this may take a minute or two)

# [serveur de messagerie](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband#serveur-de-messagerie-avec-raspberry-z%C3%A9ro)

Comment réaliser une "antenne" déportée ? Il faut stocker des messages lorsque 2 appareils ne peuvent pas communiquer en même temps ; un serveur est idéal : il stocke les messages et sert de relai pour les envoyer lorsqu'un chemin est trouvé dans le réseau.

<img width="537" height="301" alt="image" src="https://github.com/user-attachments/assets/eb0a2280-4e51-4acb-a779-d9820c622960" />

Un serveur communique en bluetooth avec le répéteur LORA ; une batterie de récupération alimente l'émetteur avec un convertisseur 5V (cercle rouge)

<img width="394" height="470" alt="image" src="https://github.com/user-attachments/assets/38b17340-d871-44f4-9019-5175e02b198e" />

Le serveur a été réduit à sa plus simple expression : le plus petit modèle Raspberry Pi ; la consommation est de 70 mA

<img width="152" height="145" alt="image" src="https://github.com/user-attachments/assets/92d2f670-af4f-42af-9759-d1d760ee349b" />

https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband

# Répéteur

Comment faire un simple Répéteur ? Avec des circuits LLCC68 ; pas encore testé mais la documentation fournit une solution

<img width="824" height="202" alt="image" src="https://github.com/user-attachments/assets/429bd851-0c99-4f2a-8cbb-15c18326d733" />


Repeater networking rules:
1. Forwarding rules, the repeater can forward data in both directions between two NETIDs.
2. In repeater mode, ADDH\ADDL is no longer used as the module address, and it is used as a NETID forwarding pairing flag.
Figure:
## Primary repeater
“Node 1” NETID is 08.
“Node 2” NETID is 33.
Primary repeater 1‘s ’ADDH\ADDL are 08,33.
So the signal sent by node 1 (08) can be forwarded to node 2 (33)
At the same time, node 1 and node 2 have the same address, so the data transmitted by node 1 can be received by node 2.
## Secondary repeater
Secondary repeater’s ADDH\ADDL are 33,05.
Therefore, Repeater 2 can forward the data of Repeater 1 to the network NETID: 05.
Thus node 3 and node 4 can receive node 1 data. Node 4 outputs data normally, and node 3 has a different address than node 1, so no
data is output.
## Two-way repeater
As shown in the figure: the data sent by node 1, the nodes 2, 4 can receive the data sent by node 2, 4, and node 1 can also receive it.

<img width="693" height="335" alt="image" src="https://github.com/user-attachments/assets/2641411f-9047-44c8-aeaa-6b78c825b552" />


modele commercial

<img width="433" height="414" alt="image" src="https://github.com/user-attachments/assets/1a856276-ecdd-4192-a181-a597347ea662" />

Comment consommer peu ? Pour réaliser un circuit à faible consommation tous les composants sont importants. Un module LORA consomme 4 à 10 mA. Un module esp32 dépasse 100 mA. Les afficheurs aussi sont gourmands s'ils restent allumés… J'ai aussi regardé les processeurs nrf52480 à 64MHz

Reticulum a failli me faire abandonner. Heureusement Jean Pierre a réussi à trouver le bogue au niveau du démarrage de RNS . Les essais de radio vont être indispensables pour une architecture solide avec le bilan indicateur d'intensité du signal reçu (RSSI) fourni automatiquement de LORA. En Bluetooth :

<img width="616" height="220" alt="image" src="https://github.com/user-attachments/assets/f6e648ce-27b1-4da8-b268-a2a5c4eef269" />

LORA est beaucoup plus sensible ;  -120 dBm suffit ; la puissance d'emission est très réduite 


# écran

Pas facile de trouver le bon pilote pour afficher sur ST7567A 128 x 64 en mode SPI a

<img width="391" height="445" alt="image" src="https://github.com/user-attachments/assets/67cf106a-e30b-4365-a0bc-b5d234f64ae2" />

Petite police

    u8g2.setFont(u8g2_font_6x10_tf);

Pour avoir des grandes polices

- u8g2_font_fub30_tf (30 pixels de haut)
- u8g2_font_fub20_tf (20 pixels)
- u8g2_font_fub25_tf (25 pixels)
- u8g2_font_logu30_tf (30 pixels, chiffres)

[CODE](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/12864.ino)

<img width="237" height="201" alt="image" src="https://github.com/user-attachments/assets/036209c1-666f-4ef1-995e-4688a4c30f6a" />

Dans les commentaires : Ça fonctionne. Il consomme 135µA en mode statique, mais cela tient compte du LDO intégré. Il utilise près de la moitié du courant par rapport à l'écran du Nokia 5110 et, comme lui, peut également conserver son affichage pendant le sommeil profond. Cependant, contrairement au Nokia 5110, vous devez maintenir CS et RST HIGH pendant le sommeil profond pour que l'écran reste allumé, en utilisant pinMode(0, OUTPUT); digitalWrite(0, HIGH); pinMode(1, SORTIE); digitalWrite(1, ÉLEVÉ); gpio_hold_en((gpio_num_t)0); GPIO_Hold_en ((GPIO_N)1); esp Sleep_enable_gpio_wakeup(); GPIO_Deep_Sleep_Hold_en (). Un écran de 260 µA qui n'est pas à encre électronique, c'est génial, et oh oui, c'est 128x64 et non 64x48. 

https://github.com/WeActStudio/WeActStudio.MatrixLCDModule/tree/master

# Nœuds fixes autonomes

Pour une réalisation autonome, la consommation doit être limitée ; s'auto-alimenter par un simple panneau solaire est possible ; Jean Pierre à Orsay a réalisé un poste RETICULUM à partir d'un simple raspberry pi

<img width="268" height="463" alt="image" src="https://github.com/user-attachments/assets/aa11777b-91dd-488a-80a8-5face87bfff1" />

sur le site gotronic.fr un poste MESHSTATIC

<img width="562" height="521" alt="image" src="https://github.com/user-attachments/assets/eb581f2a-42f2-4120-89e7-7f34def04011" />

# baisser la consommation LORA

Pour un récepteur LoRa vraiment basse conso, le but c'est de rester sous 5 mA en RX continu, voire <100 µA en duty-cycled. Voici comment faire avec E220 ou LLCC68.

1. Chiffres de base en RX
Module	RX continu	Sleep	Note
*E220-900M30S*	12 mA	2 µA	UART réveille l'ESP32
*LLCC68*	4.6 mA	0.6 µA	SPI, pas d'UART
*SX1262*	4.2 mA	0.16 µA	Idem LLCC68
*SX1276*	10.8 mA	0.2 µA	Vieille gen
Le LLCC68/SX1262 est 3x mieux que l'E220 en RX. Pour du faible conso, oublie l'E220 si possible.

2. 3 stratégies pour baisser la conso

A. RX Duty Cycled = CAD mode
Tu n'écoutes pas H24. Tu réveilles la radio 1% du temps pour faire du Channel Activity Detection.
- LLCC68 : SetRxDutyCycle hardware. 128 ms sleep, 2 ms RX → 4.6 mA * 2/130 = 70 µA moyen
- Latence max = période de sleep. Pour 128 ms, tu rates rien si l'émetteur fait un préambule >130 ms.
- RNode : rxtimeout 128 + preamble 12 côté TX

B. MCU en deep sleep, radio réveille
1. ESP32-C3 : 5 µA deep sleep
2. LLCC68 en RX Duty Cycle, DIO1 branché sur GPIO wakeup
3. Quand paquet LoRa détecté, DIO1 → ESP32 se réveille, lit le paquet puis repos
4. Conso moyenne : 70 µA radio + 5 µA ESP32 + réveils = ∼100 µA 

C. WOR avec E220
L'E220 a un mode WOR = Wake On Radio intégré.
M0=1, M1=0 → Mode WOR TX
M0=0, M1=1 → Mode WOR RX
En WOR RX : 2 mA moyen. L'E220 se réveille périodiquement, check, redort. AUX tombe à LOW quand paquet arrive. Tu mets l'ESP32 en deep sleep et AUX sur GPIO wakeup.

# Alarme faible consommation

Commentaire de Francis : En fait, ce n'est pas pour le LORA que je cherche un récepteur à faible consommation pour compléter mon alarme. Si je veux être inférieur à 0,1mA, je suis obligé d'utiliser les récepteurs de périphériques de l'alarme. C'est de la modulation OOK sans réel préambule. Ils utilisent une technique à superreaction associé à un résonateur spécifique pour avoir de la sélectivité. 
Je ne trouve pas l'équivalent dans le commerce. Les circuits LLCC68, SI446X, TICC1101, RFM69 ont tous des consommations élevées lorsqu'ils sont en mode réception 100% du temps. Le module CC1101 consomme 15mA en réception permanente. C'est beaucoup.

## modulation OOK 

<img width="485" height="188" alt="image" src="https://github.com/user-attachments/assets/d386b32d-8059-4b17-ad36-983287e6267b" />



# LORA avec nrf52840 

<img width="603" height="541" alt="image" src="https://github.com/user-attachments/assets/eb3cd7fb-c828-4f93-9209-3abad572d45d" />


Le circuit ne répond pas ; pour accéder au port USB nrf52840 mettre à zero la broche RESET rapidement

<img width="474" height="357" alt="image" src="https://github.com/user-attachments/assets/e0389a3a-c406-4a2b-8927-4bfd9ac970b2" />


## module nrf52840

https://adrelien.com/diy-meshtastic-how-to-build-your-own-meshtastic-device-with-faketec-pcb-nrf52840/

<img width="404" height="316" alt="image" src="https://github.com/user-attachments/assets/83340059-a3a9-45a6-bb19-a2289ddd35cd" />

Pour l'utiliser sur Arduino

    https://adafruit.github.io/arduino-board-index/package_adafruit_index.json

Prendre la carte "Adafruit Feather nRF52840 Express"

https://nicekeyboards.com/docs/nice-nano/getting-started/

[CODE](https://github.com/arnaudrco/exemples/tree/main/NRF52) 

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
