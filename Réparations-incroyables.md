8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Beaucoup de réparations paraissent impossibles. Avec Laurent, cela fait longtemps que nous voulions montrer comment nous avons atteint un Himalaya avec des taux de réparations exceptionnels de près de 90%. "Les routes de l'impossible" était déjà pris ; "Réparations miraculeuses" faisait pensait à une croyance ou de la magie, ce qui est quelquefois le cas ; en avant pour "Réparations incroyables". Merci Laurent !

<img width="312" height="453" alt="image" src="https://github.com/user-attachments/assets/d69c18fd-c501-4ebf-98d8-96a2464a4912" />

# Utiliser une imprimante 3D

C'est dangereux pour les enfants. Je dois refaire une rambarde pour un logement solidaire SNL ; comment faire des fixations pas chères rapidement pour faire une protection de la terrasse

<img width="460" height="450" alt="image" src="https://github.com/user-attachments/assets/10a97f07-2921-4170-80e4-4d33346d9d30" />

C'est génial l'[Impression-3D](https://github.com/arnaudrco/exemples/wiki/Impression-3D) pour réparer rapidement

# Des instruments de mesures spécifiques

## Oscillo en mode XY : traceur de caractéristiques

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
## générateurs de signaux et mesures 

Les prix des instruments de mesure font peur ? c'est rapide de monter un équipement personnel économique et performant

https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures

https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateur-de-signaux

construire son alimentation https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck

Oscilloscope [maison](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)

<img width="648" height="555" alt="image" src="https://github.com/user-attachments/assets/d0848baf-87f4-44fb-9f4a-e35dd570feaa" />



<img width="1085" height="727" alt="image" src="https://github.com/user-attachments/assets/0a6e542b-863c-4919-9aa7-f037bd3caa19" />

# assistance électrique pour vélo

Que faire lorsqu'un "Kit assistance électrique" tombe en panne ? Je n'aime pas le mot de vélo musculaire qui fait pensait à un instrument de torture ou de gymnastique. Faire du vélo est une plaisir et Laurent a transformé un simple vélo classique en vélo électrique à l'aide du kit  Yose Power. 

Défaillance d'un Mosfet après un an d'usage. 
Mauvaise surprise, l’électronique est noyée dans un gel...
Remplacement 'à la barbare'

<img width="364" height="586" alt="image" src="https://github.com/user-attachments/assets/47a967ef-57c2-4c79-8f21-84de69797fdf" />

Diagnostique immédiat, in situ,  à l'aide de l'oscillo en Testeur de composant. 

<img width="818" height="593" alt="image" src="https://github.com/user-attachments/assets/83f7198e-d934-4669-8e2d-c91837d83c48" />

Pattes du composant coupées à raz, et soudure 'dans le gel' du nouveau composant. 
Ce n'est pas beau mais ça marche. 

<img width="821" height="586" alt="image" src="https://github.com/user-attachments/assets/a10d184a-3755-4bb6-9a43-4ddbe36c1d1b" />


# Montage d'une assistance poussette. 
Ce système s’achète en kit, à monter soi même, 
et les réglages sont assez délicats: 

<img width="536" height="706" alt="image" src="https://github.com/user-attachments/assets/988405d3-be26-4e31-8b17-22b49d79b7e2" />

# Machine à pain
Pièce en "cochonium" cassée d'une machine à pain. (entraînement extérieur de la cuve) 

<img width="731" height="431" alt="image" src="https://github.com/user-attachments/assets/50f7e3b9-b46e-41bb-8117-39a90405241b" />

remplacée par une soudure sur l'axe d'une rondelle et d'un clou.

<img width="489" height="412" alt="image" src="https://github.com/user-attachments/assets/e6c8f33a-541b-4386-a910-2d5397c3b28e" />


ça marche mieux qu'avant... 
Je prévois un changement dans une dizaine d'année car cela a tendance à rouiller. 

# cafetières encrassées

les cafetières encrassées, c'est parfois cela: 
la chimie ne suffit plus dans cet état (vinaigre ou acide). L'opération s'impose: 

<img width="808" height="680" alt="image" src="https://github.com/user-attachments/assets/b85b80c2-38f9-484e-9ebb-d70bf9ffe10c" />

Démontage

<img width="516" height="618" alt="image" src="https://github.com/user-attachments/assets/3443de6d-8dd5-4fa0-b51a-fa4a4c06c9e5" />

puis remontage

<img width="457" height="375" alt="image" src="https://github.com/user-attachments/assets/6a49288a-c741-4609-8a31-92ebc626f261" />

# embobineur d’aspirateur

Un embobineur d’aspirateur, un peu moins commun que les  modèles sans satellites. 
Pas facile de remonter le tout dans le bon sens sans réfléchir un peu, ou faire de nombreux essais. 

<img width="813" height="482" alt="image" src="https://github.com/user-attachments/assets/327734f9-2024-4121-a0e1-0bfc0338cbd8" />

Ne pas hésiter à tout dérouler et redresser avec un pince.
Précaution: être seul, dans une grande pièce, lunettes, prêt à bondir si le ressort se rebiffe.

# micro onde

Démontage et stockage de pièces d'un micro onde dont le magnétron était HS.
Hors carcasse , toutes les pièces tiennent dans un carton. 
Les personnes me disaient avoir plusieurs micro ondes de ce type. Je crois que ces pièces ont déjà été utilisées.. 

<img width="728" height="587" alt="image" src="https://github.com/user-attachments/assets/d4b7cdc5-c3da-46ff-a3ab-3d226c34c3b4" />

# Mixeur

Mixeur avec transfo coupé. Certainement après une chute, la carcasse du transfo est cassée. 

<img width="283" height="699" alt="image" src="https://github.com/user-attachments/assets/d5c10c96-dafd-46ff-9a06-965a5aeb40e4" />


En déroulant une spire, nous avons pu ressouder. 
 
<img width="400" height="395" alt="image" src="https://github.com/user-attachments/assets/0eb8c40b-03c5-4730-8fb2-360b53c877b3" />

# Statuette  

Statuette recollée à la superglu après une chute. 
Ce collage ne tient pas, et la superglu abime le bois. 
Bricolage consistant à mettre une broche (en bois), à recoller avec une colle adaptée, 
et à corriger au mieux les dégâts de l'ancien collage.

<img width="277" height="668" alt="image" src="https://github.com/user-attachments/assets/dd58b1b6-9fcd-49c8-98c1-6705ae81c45d" />

# Protection de chaîne vélo

Protection de chaîne en plastique tout cassé, remplacé par un équivalent en plexiglas. 
Ca marche bien. 

<img width="832" height="649" alt="image" src="https://github.com/user-attachments/assets/63964ae2-d545-4dab-93d4-a226b9c8fc0f" />

# Magimix

Magimix première génération, fuyant depuis des années. 
Le démontage a été laborieux. 

<img width="511" height="600" alt="image" src="https://github.com/user-attachments/assets/da3ee5d6-faa1-4218-bda9-5615e1c6b830" />

Mais reparti comme neuf après démontage et nettoyage pour le plus grand bonheur de sa propriétaire. 

<img width="764" height="638" alt="image" src="https://github.com/user-attachments/assets/564e23b8-035d-4d06-8cab-0d8bd011e4c2" />


# Liens

SAV indélicat ? lire "ne pas réparer". 

https://github.com/arnaudrco/exemples/wiki/Ne-pas-r%C3%A9parer

Pièce impossible à coller ? Nous avons une soudeuse à batterie lithium, une soudeuse à plastique, des colles spéciales pour verre ... Une pièce est introuvable ? regarder ce que nous avons réalisé en impression-3D

https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure

https://github.com/arnaudrco/exemples/wiki/Impression-3D

Les freins à la réparation sont nombreux. Ce n'est pas une fatalité lire [Changer-les-usages](https://github.com/arnaudrco/visio/wiki/Changer-les-usages) 

[Des jeux anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)

[Les motifs pour ne pas réparer](https://github.com/arnaudrco/exemples/wiki/Ne-pas-r%C3%A9parer)


En parcourant les wikis vous trouverez de nombreuses références de jouets réparés qui paraissaient impossibles 

https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit

https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer

Ou de nombreux appareils Machine-à-coudre, Machine-à-café, électroménager ...

https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager

https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-coudre

https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9

nos actions sur le climat

https://github.com/arnaudrco/visio/wiki/CLIMAT

notre participation à des Prix

https://github.com/arnaudrco/visio/wiki/OLYMPIADE

La coopération avec les autres repair cafés pour la transmission des savoirs

https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs

# références

https://www.repaircafe-orsay.org/pas-a-pas/