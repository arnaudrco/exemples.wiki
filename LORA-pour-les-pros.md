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

