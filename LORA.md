8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/). 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 


# Savoir communiquer

<img width="224" height="244" alt="image" src="https://github.com/user-attachments/assets/fcfb440b-a8f5-44a0-a2cb-2f76932e3b80" />

Laura, j’aurai tant à apprendre de toi
Tous ces mots tendres qu’on sait
Moi je ne les sais pas

Savoir communiquer n'est pas facile ; LoRA aussi est française ; nous avons la chance d'avoir un bon réseau fibré et maintenant nous préparons une couverture avec LORA pour la vallée de l'Yvette et plus !


| NIVEAU | commentaire |
| --- | --- |
| LORA pur| couche "radio" indispensable ; essais à faire en 868 et 433 MHz avec 4 modes de communication  |
| MESH | produits mondialement reconnus,  pas de recherche associée : il faut rester sur les réglages |
| RETICULUM | complexe, repose sur 1 inventeur principalement, multibande, prometteur |
| FRUGAL | Pi maitrisé grace à Jean Pierre ; nrf52480 prometteur |

[Présentation](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/2026%2005%2019%20Pr%C3%A9sentation%20Lora%20par%20Arnaud.pdf)

Article https://www.anumby.org/batir-avec-lora-un-nouvel-internet/

https://www.anumby.org/realisation-dun-reseau-lora-frugal/

# [Construire](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Meshcore#construction-de-modules) LORA

voici notre module à moins de 10 euros ; la consommation est extrêmement réduite avec le nrf52840 ; le circuit imprimé PCB coûte moins de 50 cts 

<img width="550" height="399" alt="image" src="https://github.com/user-attachments/assets/a0609ec0-c85d-49b2-89cd-c55de6600b83" />


il exsite des boitiers commerciaux

<img width="251" height="224" alt="image" src="https://github.com/user-attachments/assets/bf8221aa-2ca3-4f52-bf98-b68924fc850e" />

ou faire son boitier avec une imprimante 3D 

<img width="596" height="433" alt="image" src="https://github.com/user-attachments/assets/9a3d183f-16b6-4bf5-a839-663f97d754cb" />

https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Meshcore#construction-de-modules

# Présentation journée des associations 2026

un réseau LORA utilitaire, pédagogique, technologique

Kit Lora avec réponduer qui envoie "bonjour anumby" toutes les secondes

Laurent, un bénévole d'Orsay a lancé un projet éducatif pour les élèves de MONDETOUR en 433 MHz autour de ruches : nous avons déjà un jeu de 3 ou 4 répondeurs 

<img width="331" height="265" alt="image" src="https://github.com/user-attachments/assets/5d2ef612-390c-46b8-8dff-585df4e1ccd2" />

Avec le téléphone de Fred et un poste fixe : une démo MESH avec un poste fixe ( LORA PICO ou T114 )

Avec un ancien téléphone sans carte SIM : une démo RETICULUM avec un poste fixe ( HELTEC ou ce que l'on veut)

Frugal est en cours avec écran LCD , NRF52 et 2 serveurs messagerie à base RASPBERRY.

matériels pour rentrée 2026

    jeu de 2 LR30
    commande groupée de RASPBERRY ( avec réduction KUBII )

# Balise en Python

Il faut avoir 2 modules ; une balise envoie "hello" 

<img width="592" height="368" alt="image" src="https://github.com/user-attachments/assets/3eb930ca-0543-428e-a8f3-28cf0d6cd2ca" />



LORA est maintenant bien connu, documenté, avec des principes clairs ; ce n'est plus un sujet de recherche en tant que tel ; monter une architecture autour de cette technologie est par contre l'objet d'une intense compétition pour avoir des communications décentralisées.

Cela a mal commencé ! Fred a été très décu par son module tout fait, reposant sur meshstatic mondialement répandu .. mais sans personne autour pour communiquer ; nous avons acheté d'autres modules équivalents sans succès puisqu'il nous manquait l'infrastructure réseau ; par contre monter une simple radio LORA est amusant ; avec LORA, je redécouvre les avantages du partage "peer to peer" en réalisant mon propre réseau : ici avec 2 modules LORA posés cote à cote ; je peux lire l'atténuation du parcours "RSSI" ; ici pour les essais de communication chacun envoie son compteur 80, 81 pour l'un 90, 91 pour l'autre

<img width="564" height="680" alt="image" src="https://github.com/user-attachments/assets/27eb234a-cfa8-44e8-b6f2-c03dced6c77d" />

LORA a plusieurs modes de transmission : pour un "broadcast" à longue distance : les radio-amateurs ont le Protocole KISS ; en utilisant l'adresse 0 ( je reçois tous les messages ) et -1 ( FF FF FF FF ) : je communique sur l'ensemble du réseau 

<img width="460" height="239" alt="image" src="https://github.com/user-attachments/assets/2be79c1f-0224-4682-9a5b-d83cff976335" />


## les différents modules du commerce

Comment réaliser des kits de communication radio LORA ? En bas de gauche à droite LR02 en 400 et 900 MHz, LR22 , LR30 ( montage pro pour RETICULUM ) LR32 acceptant 400 jusqu'à 900. Rangée du haut les interfaces de communication sur USB ( série UART et récupération d'un UART pour esp01 ) et la balise esp8266 qui émet toutes les 3 secondes et reçoit les messages sur écran OLED

<img width="1058" height="642" alt="image" src="https://github.com/user-attachments/assets/81f3f28e-846b-4cee-aef6-aa017cb1167a" />

communication RX TX (UART)

<img width="748" height="334" alt="image" src="https://github.com/user-attachments/assets/e51ac822-2126-429b-aaaf-e40234630d95" />

les modules du commerce ont une interface non standards ; le module LoRa UART DX-LR32 repond à la commande AT par "OK

    OK
    +MODE=0
    +CHANNEL=41
    +POWE=22
    +MAC=ff,ff
    +BAUD=3
    +SLEEP=2

##  interface pour PC

L'interface arduino n'est pas toujours possible sur un raspberry par exemple ; utilisation d'un PC ou un raspberry avec une puce LORA en liaison série

    import serial
    ser = serial.Serial('/dev/ttyS0', 9600, timeout=1)

    def send_lora(data):
        ser.write(data.encode() + b'\n')

    def read_lora():
       return ser.readline().decode().strip()

## Exemple

    send_lora('HELLO')
    print(read_lora())


Comment envoyer et recevoir des messages ? Tous les modules LORA utilisant une interface serie "UART" ne sont pas identiques. J'ai commencé un script utilisable sous Thonny avec l'interface graphique tkinter

<img width="567" height="281" alt="image" src="https://github.com/user-attachments/assets/5448b3cf-ca0a-4d0c-a496-c97b5c901071" />

Pour ajouter la prise en compte des commandes AT

<img width="565" height="412" alt="image" src="https://github.com/user-attachments/assets/a233f46f-4f33-4498-9476-87d4b655063b" />

[SCRIPT](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/script.py)


# Comprendre LORA avec une simple balise

## sans programmation

comment avoir une installation minimale LORA indépendante des évolutions de matériel et de logiciel ? Les constructeurs ne sont pas raisonnables :  la prise en charge d'un récepteur/emetteur HELTEC V2 n'est plus prise en charge depuis la sortie de la version V3 et V4 ; des améliorations des surcouches de réseau "mesh" rendent obsoletes les matériels précédents ; voici un dispositif contenant le protocole LORA avec une simmple communication vers le controleur à deux fils ( rx/tx )

## avec une LED

Bip bip avec un flash de 10 ms pour chaque réception d'un caractère ! en utilisant 2 modules LORA et 2 esp8266, voici de quoi s'amuser ! Si j'appuie sur le bouton reset sur un des modules, la LED s'allume sur l'autre module

le code reçoit et renvoie les caractères  

<img width="249" height="127" alt="image" src="https://github.com/user-attachments/assets/1243caad-d497-4f6e-8850-cde4a907f9bc" />

le montage de mischianti a été simplifié : pas besoin de résistances "pullup" pour mon module 

 * E220         ----- Wemos D1 mini
 * M0         ----- GND
 * M1         ----- GND
 * TX         ----- PIN D2 
 * RX         ----- PIN D3
 * AUX        ----- Not connected
 * VCC        ----- 5v
 * GND        ----- GND

<img width="255" height="283" alt="image" src="https://github.com/user-attachments/assets/cd5335a8-adde-4c18-b92a-ccfc70e17a17" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

## version avec écran

<img width="385" height="509" alt="image" src="https://github.com/user-attachments/assets/7c8755ad-63e5-445e-a0d3-07d9a0d07bb8" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

## version avec écran et version PC

<img width="898" height="677" alt="image" src="https://github.com/user-attachments/assets/85841be1-73f6-4769-a336-90784f87b483" />

Attention, les broches M0 et M1 des modules E220 doivent être à 0V ; avec un [script](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/E220.py) python pour lire sur USB

<img width="175" height="189" alt="image" src="https://github.com/user-attachments/assets/11568f0e-b1d4-42e1-9e81-86f534c062b6" />


# commencer avec LORA

## modules LORA

Cela parait complique de faire un réseau ; le matériel est simple ; les modules LORA sont très économiques comme le XL 1262 avec un choix des fréquences 433 MHz ( comme pour les télécommandes de garage ) 868 ( une bande ouverte en Europe ISM )

<img width="253" height="252" alt="image" src="https://github.com/user-attachments/assets/37f9b7f1-ca02-4e3b-999f-eb8266ca013c" />


# mode TTY

certaines versions de modules LORA sont directement en TX/RX ( comme le E220-900T22D ). Pour LINUX, les interfaces arduino ou Thonny ont des consoles pour faire apparaitre le texte ; screen est très bien

    sudo apt install screen
    screen /dev/ttyUSB0 115200

# LORA programmé en python


## avec un pico et un module LORA en mode TX/RX 

<img width="399" height="560" alt="image" src="https://github.com/user-attachments/assets/68a2ef64-c237-45b5-8669-5568caec18f3" />

code [ICI](https://github.com/arnaudrco/exemples/blob/main/lora.py)

<img width="636" height="243" alt="image" src="https://github.com/user-attachments/assets/95f66c7b-80b6-47d6-bfc1-cd058cb00158" />

### branchement LLCC68

<img width="721" height="322" alt="image" src="https://github.com/user-attachments/assets/879380b8-4c28-4bd2-a9ab-e54dff3e0bc7" />


https://domoticx.net/docs/lora-communication-advanced/



LORA
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Comprendre les composants
* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [propagation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Propagation)
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)


