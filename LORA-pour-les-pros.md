8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

j'ai testé des montages avec des modules en laison série : 2 fils suffisent (RX et TX) mais ils ne sont pas pris en compte par des réseaux comme MESHSTATIC ; j'utilise maintenant le mode "SPI" avec au moins 3 fils comme pour les afficheurs ; amusons nous à les programmer ! 

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/7321c59b-fb94-4d58-beb5-e94490ac5ce5" />

https://www.framboise314.fr/meshtastic-demarrer-en-meshtastic/

# Meshstatic 

## reférence

<img width="607" height="379" alt="image" src="https://github.com/user-attachments/assets/ecd6041b-cb0a-4a39-bbff-2ed23cea99da" />

https://youtube.com/watch?v=MGg-b8UCYGI

pour Meshstatic, il faut rester "mainstream", prendre 868 MHz, ne pas toucher au réglage LONGFAST ; pour les noeuds la solutiuon T114 avec le processeur NRF est l'avenir ; ses impressions 3D sont proposées avec BAMBULAB  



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

## test

     https://client.meshtastic.org/nodes

<img width="1035" height="598" alt="image" src="https://github.com/user-attachments/assets/f5589bbf-2374-42ef-a476-31fa28a02c0a" />

# qualité de transmission (RSSI)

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
