8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

L'impression 3D parait souvent inaccessible. Depuis la création du repair café Orsay , l'impression 3D est utilisée pour les réparations, pour apprendre son utilisation et les possibilités offertes, ou même la réalisation de protection et de respirateurs pendant la COVID

# Modélisation d'objets avec Openscad

## Un Lego

c'est un jeu de Lego de choisir des blocs élémentaires et d'utiliser des fonctions  comme des additions ou des intersections sur les blocs

union() : nous ajoutons des blocs 

<img width="206" height="214" alt="image" src="https://github.com/user-attachments/assets/a1779213-97f0-441c-ac7f-070c6541a6fa" />

difference() : nous évidons un bloc d'un autre bloc

<img width="174" height="210" alt="image" src="https://github.com/user-attachments/assets/39ac6c09-6c9d-46a2-aa49-f522af2a75a4" />

intersection() 

<img width="173" height="182" alt="image" src="https://github.com/user-attachments/assets/d78ce04b-8a37-4991-b95e-1f2c75ee2ba3" />

## Modélisation programmable

un objet est réalisé par l’exécution d'un programme

Pas facile de trouver comment modéliser une pièce ; très mathématique ; j'aime bien la possibilité de paramétrer le nombre n de bougies pour un chandelier ( n=5 ) et de voir immédiatement la réalisation de l'objet 

<img width="261" height="268" alt="image" src="https://github.com/user-attachments/assets/1a5dc898-0bdb-4ef0-9b1f-385aeaa14b16" />

Le chandelier à n branches est dans le menu des exemples ; amusez vous à programmer une [hélice](https://mastering-openscad.eu/buch/example_10/) 

<img width="262" height="195" alt="image" src="https://github.com/user-attachments/assets/6d30835d-25ba-49f0-bd1c-8a5a75db910c" />

[un roulement à n billes](https://www.bitsbytesandpieces.com/home/openscad-what-is-it-and-why-use-it)

<img width="1356" height="490" alt="image" src="https://github.com/user-attachments/assets/23f032a3-e232-4068-837f-b6ad073c8bae" />

un peu plus difficile un [engrenage](https://www.bitsbytesandpieces.com/home/openscad-what-is-it-and-why-use-it) d'un moteur pas à pas avec sa solution


<img width="1024" height="551" alt="image" src="https://github.com/user-attachments/assets/826be12a-bc6f-44fe-a63e-4c61464658bc" />


## des [bibliothèques](https://openscad.org/libraries.html) de fonctions

<img width="362" height="316" alt="image" src="https://github.com/user-attachments/assets/75c6d061-8f86-413d-9a7f-81bdfce1fa4d" />

openscad a de belles [bibliothèques](https://openscad.org/libraries.html) de modélisations

## [Galerie](https://openscad.org/gallery.html) d'objets

boitier raspberry Pi

<img width="256" height="192" alt="image" src="https://github.com/user-attachments/assets/1ce83499-e533-49a9-b7ff-ec58aa5bb6ee" />

et même une [imprimante 3D](https://github.com/martinbudden/BabyCube)

<img width="430" height="433" alt="image" src="https://github.com/user-attachments/assets/27e33226-97f9-452c-bb95-3202a7bbfef4" />

et sa réalisation

<img width="1000" height="1064" alt="image" src="https://github.com/user-attachments/assets/8fcf13c7-ff2d-411a-b7d1-445e87399e24" />

## rambarde de terrasse

La rambarde est livrée sans fixation

<img width="460" height="450" alt="image" src="https://github.com/user-attachments/assets/64840323-10a6-498d-9ba9-3f06bd067b03" />


comment faire tenir une plaque de protection en plexi sur la rambarde ? Cela parait simple ; vous prenez deux cylindres pour tenir la plaque de protection en plexi et vous évider le passage d'une barre de protection et un autre évidemment pour faire passer un écrou pour serrer la plaque 


<img width="789" height="520" alt="image" src="https://github.com/user-attachments/assets/4c934634-83c3-4cf6-8ebf-f02c1573ab90" />


voici la pièce réalisée avec [Cura](https://ultimaker.com/fr/software/ultimaker-cura/) et [openscad](https://openscad.org/downloads.html#linux)


<img width="811" height="584" alt="image" src="https://github.com/user-attachments/assets/6e500aff-ace7-45df-89f9-bf579e89eb59" />

## Exemples de [fonctions](https://github.com/thehans/FunctionalOpenSCAD) de base


2D Primitives

    square(size=1, center=false, r=0)
    circle(r=1, c=[0,0], internal=false, d)

3D Primitives

    cube(size=1, center=false)
    sphere(r=1, d)
    cylinder(h=1, r1, r2, center=false, r, d, d1, d2)

2D to 3D

    linear_extrude(height=100, center=false, convexity=1, twist=0, slices, scale=1.0, poly)
    rotate_extrude(angle=360, offsetAngle=0, center=false, v_offset=0, i_offset=0, poly)

## [Fonctions](https://github.com/thehans/FunctionalOpenSCAD) "built in"

illustration de la somme de [minkowski](https://en.wikibooks.org/wiki/File:Openscad_minkowski_example_2a.png) d'une boite et d'un cylindre

<img width="250" height="187" alt="image" src="https://github.com/user-attachments/assets/aeca33bf-6f71-4210-8d50-f94116a0d559" />

3D to 2D

[projection](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#projection)

Transform

[offset](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#offset)
[minkowski](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#minkowski)
[hull](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#hull)

Booleans

[union](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#union)
[difference](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#difference)
[intersection](https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#intersection)

# Actions communes avec FABLAB

[en cours de définition]

La modélisation pour imaginer la solution d'une réparation à l'aide de 3D est complexe. La mutualisation des compétences sera bénéfique. Nous disposons d'un Apple i7 avec un écran de grande taille et des imprimantes 3D. De nombreux bénévoles ont une bonne expérience 

activités pour les adhérents

<img width="1023" height="501" alt="image" src="https://github.com/user-attachments/assets/d817dc53-75ce-4543-ba54-5c2881ca0e25" />

Actions pour les scolaires et pour tous

<img width="824" height="534" alt="image" src="https://github.com/user-attachments/assets/8065a05c-8a28-47ab-9c39-242647b332ce" />


# Réparation à l'aide de pièces imprimées

## Un nettoyeur à haute pression

Témoignage de José : Une réparation du porte-lance de mon nettoyeur haute-pression, cassé pendant le nettoyage de la maison d'un ami, après les dernières inondations. Avec impression 3D du support de lance. 

voici la pièce à changer

![image](https://github.com/user-attachments/assets/e2887031-2d83-4b9f-83af-4c2ab9524510)

### esquisse d'une solution 

![image](https://github.com/user-attachments/assets/797b8ab3-5df8-45ad-9b3b-c15ce442b3de)

### modélisation de la pièce à réaliser 

avec SolidWorks

![image](https://github.com/user-attachments/assets/d7de73bd-2b7c-48a6-bf6c-7d8c1daf3243)


### impression 3D de la pièce

![image](https://github.com/user-attachments/assets/f33a2f80-4b05-46a0-94b2-d1c3895bc849)

voici la pièce imprimée

![image](https://github.com/user-attachments/assets/adafb2a9-4cdd-4c9c-86d2-f656dfbe6b88)

C'est réparé !

![image](https://github.com/user-attachments/assets/03bd64af-f536-48c0-8f28-4bb5c035139b)


# Pièce de tronçonneuse

Comment réparer des appareils lorsque les pièces sont introuvables ? Un blender en panne , un mixeur ou une tronçonneuse : il suffit quelquefois d’une seule pièce pour que l’appareil devienne inutilisable. La pièce orange de réparation est installée sur une tronçonneuse ici :

![image](https://user-images.githubusercontent.com/90700891/218245804-642dd358-bdf0-46f5-8e84-2bdc9b49c9d7.png)

Lire l'article https://www.repaircafe-orsay.org/impression-en-3d/

# Cache de porte coulissante

La clenche de porte coulissante a du être enlevée pour mettre un frigo ; avec un cache c'est mieux !

<img width="679" height="677" alt="image" src="https://github.com/user-attachments/assets/d76afbf2-1493-42af-b18f-7b6c4094ec72" />

# bouton pour cuisinière

J'arrive dans un logement ; il manque les boutons pour la cuisinière ; essai d'un nouveau bouton à droite

<img width="930" height="469" alt="image" src="https://github.com/user-attachments/assets/4f73d265-64dc-47d8-8fcd-6fc0a2833ed8" />

c'est pratique il y a un modèle tout fait sur internet !

# COVID

Réalisation du tube en 3D pour le respirateur construit à partir d'un masque de plongée

<img width="352" height="709" alt="image" src="https://github.com/user-attachments/assets/0f674a85-8fef-4003-96b8-42d5ea7d3723" />


Un médecin réanimateur m'a demandé pour un hôpital des adaptateurs pour des respirateurs.  Nous sommes plusieurs au sein de l’association REPAIR CAFE a avoir utilisé nos imprimantes 3D pour réaliser des protections et des respirateurs. 

## protections

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/a2f79d37-9b57-46f1-9dcd-8306239d33d9" />

# numérisation des archives photographiques

J'ai entrepris la numérisation des archives photographiques familiales de mon père. J'ai presque un mètre cube entre les photos et les films. J'ai commencé par les pellicules 120 (6×6) des années 1950, mais il y a aussi du 135 (24×36) et, à ma grande surprise, d'autres formats comme du 127 (4×4).

Je n'ai pas de problème avec le 120 et le 135 puisque des porte-films sont fournis avec le scanner. En passant, le problème initial était que la bibliothèque SANE de Linux n'envoie pas la commande idoine pour passer le scanner en 16 bits bien que l'UI le propose. Comme les vues sont sous-exposées, c'est impératif sinon, les ombres sont bouchées. J'ai fini par trouver une logiciel (et son driver) qui me permet de profiter de toute la puissance de mon scanner.

Comme les pellicules 127 sont restées enroulées pendant 50+ ans, il est impératif de les pincer. Je ne peux pas me contenter de les poser sur la vitre et d'espérer que le couvercle fera l'affaire. Je me suis alors dit que je pourrais remplacer le volet du porte-films par une pièce guidant correctement la pellicule plus étroite que le 120. Donc me voila avec mon pied à coulisse pour relever les cotes et imaginer un volet adapté. Je pensais pouvoir utiliser l'imprimante 3D de mon fils, mais il m'a dit que son plateau ne pouvait gérer que 20×20cm, ce qui est trop petit pour la longueur du volet.

Je suis aussi pris d'un doute sur la précision des imprimantes "amateur". J'ai un retrait de 0,1mm correspondant à l'épaisseur de la pellicule. Je ne suis pas sûr que les imprimantes avec fil fusible permettent une telle précision. En dehors de cette cote, il faut tabler sur 0,5mm, notamment pour la charnière du volet sur les axes du cadre du porte-film.

Voici l'état de ma maquette après 3 jours de travail (ça fait si longtemps que j'ai travaillé avec FreeCAD que j'ai presque tout oublié):


<img width="932" height="550" alt="image" src="https://github.com/user-attachments/assets/01c2cd63-4ed0-4351-b223-91aaf05c21cd" />


# Références

Issues de la présentation FABLAB Orsay

[Thingiverse](https://www.thingiverse.com/) pour télécharger des objets 3D
[Printables](https://www.printables.com/?lang=fr) pour télécharger des objets 3D 
[Resources de formation Fusion 360](https://www.autodesk.com/fr/support/technical/)

Logiciels recommandés

[Fusion 360](https://www.autodesk.com/ca-fr/products/fusion-360/personal) (version gratuite pour un usage personnel)
[Tinkercad](https://www.tinkercad.com/3d-design) (gratuit, facile d’utilisation, sans installation à partir de votre navigateur)
3DSlash
Fusion 360 Autodesk
Blender
[freecad 3d](https://www.freecad.org/index.php?lang=fr)  
[openscad](https://openscad.org/downloads.html#linux) pour les passionnes de math



## imprimantes

les premières imprimantes étaient à construire ... à partir d'une imprimante. l’électronique ancienne Anet A8

<img width="696" height="462" alt="image" src="https://github.com/user-attachments/assets/04223294-d185-4df5-9288-b5da32e4a89e" />

Elle se trouve encore

<img width="760" height="561" alt="image" src="https://github.com/user-attachments/assets/af7695ae-6675-492c-bfc6-c76e6324ad23" />

Pages connexes :
* [ Réalisations 3D](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D)
* [ Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [ Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [ Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [ Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [ Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)

1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
<img width="352" height="709" alt="image" src="https://github.com/user-attachments/assets/44bf0017-0261-4dd8-90bf-43080eb5af96" />

1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)