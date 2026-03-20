8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Nous apprenons à tester des composants directement sur une carte d'électronique avec le nouveau [traceur](https://github.com/arnaudrco/exemples/wiki/Traceur-de-caract%C3%A9ristiques) de Laurent. Suivez Laurent c'est magique 

# Réalisation de l'appareil

Il y a un peu de soudure à faire ; voici l'appareil complet à brancher sur un oscilloscope ( rouge et bleu ) avec des prises de récupération  deux fils de sonde ( jaune et rouge ) et un vieux transformateur pour l'alimenter ; il tient dans une minuscule boite de 12 cm !

<img width="507" height="516" alt="image" src="https://github.com/user-attachments/assets/aa17f455-bcd4-4224-b3b2-3909514aa0cf" />

Plan de l'appareil

<img width="306" height="186" alt="image" src="https://github.com/user-attachments/assets/1ce66380-c1fd-4936-b417-e62c1654414c" />

image lue pour une diode

<img width="436" height="477" alt="image" src="https://github.com/user-attachments/assets/c1a45478-4523-46d1-b7db-3fec5bd9b270" />

ou branchée dans l'autre sens

<img width="198" height="272" alt="image" src="https://github.com/user-attachments/assets/b2913317-889a-4125-8ced-f435182ada5c" />

# test de composants


Les composants ne sont pas toujours dessoudables ou facilement accessibles ;  un oscillo, un vieux transfo et une résistance et Laurent a construit un traceur de caractéristiques pour connaitre le comportement d'un composant défectueux

<img width="780" height="580" alt="image" src="https://github.com/user-attachments/assets/c03104a8-e0d2-40fa-aa85-a004c5a5ddd3" />

Les composants ont souvent plusieurs broches ; en mode XY une résistance donne une belle droite bien linéaire ; une diode présente un coude ; une capacité va donner une ellipse ...

<img width="630" height="149" alt="image" src="https://github.com/user-attachments/assets/1e23b45d-b365-43d2-91ce-ff7fc0820d10" />


Pour une diode ( cercle vert )

<img width="582" height="285" alt="image" src="https://github.com/user-attachments/assets/fcc96644-86ba-4561-8144-93748c0827f5" />

Il faut avec accés au mode XY. Un oscilloscope réglé en mode XY devient un excellent traceur de caractéristiques. Les deux sondes sont branchées sur le composant a tester et une borne du transformateur basse tension ( quelques volts suffisent ). Cela donne de belles figures de Lissajous

<img width="317" height="159" alt="image" src="https://github.com/user-attachments/assets/b21f270d-6ed5-48f4-a8bc-daab8a48a85e" />

Lire plus https://cpge-paradise.com/pdf/notice-oscilloscope.pdf


Le principe est d'alimenter un composant à tester (dut, Design Under Test) avec une source de tension sinusoïdale. 
et de mesurer le courant qui traverse le composant.

En X, l'entrée Tension aux bornes du montage
En Y, l'entrée Courant passant dans le montage. 

On a directement sur l’écran en XY la caractéristique Tension Courant.  
On peut régler la sensibilité sur l'oscillo du X et du Y pour zoomer sur une partie des courbes, tension et ou courant. 

montage : il faut en sortie du transfo une ou plusieurs résistances pour limiter la tension à vide, 
et une résistance de limitation de court circuit qui permet de mesurer le courant. 
Et une masse commune aux deux sondes X et Y. 

Laurent a fait deux montages aux deux sorties d'un petit transfo 220v -> 2x12V 
de façon à avoir deux gammes de mesure, avec pour chacune des deux gammes: 
- une masse
- une entrée (sonde 1) qui délivre la tension aux bornes du DUT : la tension en X  
- une entrée (sonde 2) qui délivre la tension aux bornes d'une résistance en série avec le DUT :le courant Y  
- Les deux fils à appliquer au DUT. 

De tête, à vérifier...   
j'ai limité les tensions (à vide) et les courants de court circuit à respectivement 3V,  10mA   et 6V 100mA

Avec ces valeurs très faibles, on ne grille strictement rien, même les entrées numériques les plus fragiles.

Laurent envisage refaire un petit montage un peu plus soigné avec des bouts de fils directement à brancher sur l'oscillo. 
et un boitier plus petit. 

Ce montage est parfois appelé Octopuss sur le net, sans doute en rapport avec le nombre de fils qui sortent d'un 
aussi petit montage (Masse Oscillo, entréeX, entrée Y, DUT1, DUT2, alimentation secteur). 

Ce montage, et l'affichage était souvent intégré dans les oscillos analogiques. 
Avec un oscillo numérique, l'affichage est parfois un peu moins joli, mais on peut figer, faire des mesures. 
Attention avec certains oscillos numériques, le mode XY est très pauvre (triggers, echantillonage non reglables) 
et on ne voit rien, ou alors uniquement au bout de quelques secondes, ce qui rend ce mode non utilisable.

### Passage en mode XY

il faut un ou deux générateur de fréquence pour faire de belles figures Lissajous ; mais voici un montage avec un seul générateur de fréquence ( à gauche )

<img width="496" height="562" alt="image" src="https://github.com/user-attachments/assets/fe702b1c-1be5-4cbd-bbac-a7c4d2441dc8" />

J'ai réglé mon oscillo en XY

<img width="721" height="431" alt="image" src="https://github.com/user-attachments/assets/1ff71284-dc92-4ab5-9fdb-8c83da401f91" />
 
Voici ce que donne le mode d'emploi "Using X-Y Mode"

Viewing Phase Differences between Two Channel Signals
For example, you need to measure the change in a phase across a circuit network.
Connect the oscilloscope with circuitry and view the input and output of the circuit in XY mode.


Avec une résistance 

<img width="292" height="190" alt="image" src="https://github.com/user-attachments/assets/cf7ffc9a-e37d-4ecc-85b9-7160a2968cdb" />

Avec une capacité

<img width="280" height="196" alt="image" src="https://github.com/user-attachments/assets/ede8d2e0-2dbe-4696-81ef-56c0c407780b" />

Avec deux sorties du générateur sinus et carré !

<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/212ab2ea-ad40-4049-ba45-17983c0d0e6b" />

Le passage en mode XY peut donner de très belles figures 

<img width="800" height="480" alt="image" src="https://github.com/user-attachments/assets/b04afd94-2fd0-424c-8d7f-4c215f032216" />

### mode d'emploi 

trouver le mode d'emploi pour passer en XY est souvent rebutant ; voici celui d'un fabricant ci après ; pour mon oscillo fnirsi il est directement accessible dans le menu, ne vous découragez pas et cherchez XY dans les menus ! 

Follow the steps below.
1.
First, prepare two oscilloscope probes and set the switches to 10X on both probes.
2.
Push the CH1 MENU button and set the Probe option attenuation to 10X; push the CH2
MENU button and set the Probe option attenuation to 10X.
3.
Connect the CH1 probe to the input of the network, and connect the CH2 probe to the output.
4.
Push the AUTOSET button.
5.
Turn the VOLTS/DIV knobs to display approximately the same amplitude signals on each
channel.
6.
Push the DISPLAY button to see the Display menu.
7.
Push the Format option button and select XY.