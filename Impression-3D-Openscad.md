8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Vous pouvez réparer à [Orsay](https://github.com/arnaudrco/exemples/wiki/Impression-3D) et[ Bures](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D),
[amusez vous à concevoir un objet en ligne sans programmer](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D-Tinkercad)
[programmer un objet avec un logiciel libre](https://github.com/arnaudrco/exemples/wiki/Impression-3D-Openscad) Table ronde Salle des Muses samedi 25 octobre 2025 15h 17h "impression 3D pour réparer" [inscription](https://framadate.org/paGajQICk9F5tfXH)

Les objets 3D sur internet ont souvent mal adaptés : mauvaise dimension, il faudrait ajouter un bout d'un côté, rogner une autre partie .. J'aime bien cet outil très léger et rapide digne d'être dans la boite à outils du réparateur. Avec quelques fonctions de base, il est puissant et paramétrable. 

## les 3 boutons magiques

    F5 visualise (instantané)
    F6 calcul le rendu
    F7 impression 3D

## conseil

avant de commencer des découpages ou des intersections, je commence à tracer les différents objets ; rayon est la dimension finale ; je pose par exemple une sphere, un cube et un cone ; il faut mettre un ";" au bout de chaque ligne ; après seulement j'enlève les morceaux en trop comme pour l'épaulette plus loin.

<img width="312" height="308" alt="image" src="https://github.com/user-attachments/assets/1535a57e-644b-491e-af52-5d8f59f5b500" />

    rayon=10 ;
    sphere(r=rayon) ;
    cube([2 * rayon, 2 * rayon, 2 * rayon], center = false);
    cylinder(h= 8 * rayon, d1= 0, d2 = rayon, center =true);

Et voila une belle tranche de gateau !

<img width="344" height="257" alt="image" src="https://github.com/user-attachments/assets/89cfa104-64c1-472e-b094-50b99ef238f9" />

    rayon=10 ; intersection(){ sphere(r=rayon) ; cube([2 * rayon, 2 * rayon, 2 * rayon], center = false); cylinder(h= 8 * rayon, d1= 0, d2 = 2 * rayon, center =true);};

# Pièce pour lave-vaisselle

Question de Marianne : Les supports de galets du tiroir supérieur de mon lave-vaisselle ont besoin d'être remplacés... J'ai fait un modèle Openscad (ci-joint) pour tenter de les imprimer en 3D.
C'est la première fois que je prépare une impression 3D, 
J'ai 2 questions :
- le modèle est-il raisonnablement correct ? (le rendu visuel est bon, et j'ai pris garde de bien "enfoncer" les pièces les unes dans les autres pour ne pas avoir de jonction trop fragile. Mais je me demande par exemple si les colerettes peuvent tenir au cours de l'impression ou s'il faut prévoir un support en dessous, ce genre de chose).
- du filament qui tiendra les conditions d'un lave-vaisselle (chaud et humide...) et qui tant qu'à faire ne soit pas trop toxique existe-t-il et est-il disponible ?

<img width="724" height="564" alt="image" src="https://github.com/user-attachments/assets/a4737ec5-f34f-4fca-8edb-3345453f2d4e" />

[CODE](https://github.com/arnaudrco/exemples/blob/main/3D/Readme.md)

# Un bouton poussoir

Thierry n'a pas trouvé le bouton ressort pour réparer sa clé de voiture ; il existe des [boutons](https://www.thingiverse.com/thing:3594078) ; il manquait un ressort à réaliser soi-même  

<img width="787" height="442" alt="image" src="https://github.com/user-attachments/assets/f8ad8393-1a92-459a-98df-93e3a4d61f41" />

## vue de dessus

<img width="368" height="260" alt="image" src="https://github.com/user-attachments/assets/17631879-48e2-45cf-b6db-b554aa5b4121" />

## vue de dessous
<img width="412" height="306" alt="image" src="https://github.com/user-attachments/assets/633efb96-6da7-47ec-8988-caa1c946b649" />

bouton poussoir pour remplacer l'appui en caoutchouc déchiré/tombé d'une coque de clé Dacia à 2 trous (modèle années 2010) : code [ici](https://github.com/arnaudrco/exemples/blob/main/boutpouss.scad)

# Réaliser une épaulette 

<img width="252" height="233" alt="image" src="https://github.com/user-attachments/assets/4eddce4c-d747-4783-89a6-5ebfb24636ed" />

Christine a apporté un mannequin, il manque un embout pour le bras

<img width="660" height="524" alt="image" src="https://github.com/user-attachments/assets/29120034-c55c-4f74-833c-508c94688ee8" />

Je dessine une sphère et un cube

<img width="283" height="184" alt="image" src="https://github.com/user-attachments/assets/5497accb-54d9-4ebb-be4d-4bd87d1ae60a" />


    rayon=10 ; sphere(r=rayon) ;
    translate([0,0,rayon / 2] ) cube([2 * rayon, 2 * rayon, 2 * rayon], center = true);

Je fais la difference : 

<img width="239" height="187" alt="image" src="https://github.com/user-attachments/assets/dd9bd56c-0f03-4379-a8c6-409a24401f0d" />


    difference() {rayon=10 ; sphere(r=rayon) ;
    translate([0,0,rayon / 2] ) cube([2 * rayon, 2 * rayon, 2 * rayon], center = true);}

Le montage n'est pas stable si je rajoute un pied : c'est facile de faire des vis ( voir plus bas ) ou tarauder un trou aussi

<img width="210" height="152" alt="image" src="https://github.com/user-attachments/assets/22719ae6-f716-44c6-8919-3dbf4c4b3202" />


# [Théorie des ensembles](https://github.com/anumby-source/jouets/wiki/Math#th%C3%A9orie-des-ensembles)

Pour ceux qui aiment la [Théorie des ensembles](https://github.com/anumby-source/jouets/wiki/Math#th%C3%A9orie-des-ensembles)

Pas facile de réaliser un beau boîtier pour un [PowerBank](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures) toutes tensions . Ajouter un boîtier et un cube

<img width="682" height="381" alt="image" src="https://github.com/user-attachments/assets/477340a5-d2a8-493b-bea1-b97e3f61fa66" />

Si je demande l'intersection

<img width="390" height="247" alt="image" src="https://github.com/user-attachments/assets/f6acefb1-f440-467f-a308-5271864b8711" />

intersection(){ import("DC-DC_stepdown_XL4005.STL");
cube([100, 100, 10], center = true);
}

Remplacer DCxxx par votre fichier et faire F5. Magique ?

# Piège à moustiques

comment modifier des objets trouvés sur internet ? J'ai trouvé un "extracteur de fumée" qui est pratiquement ce que je cherche ; avec un glisser-déposer , je pose le fichier STL de l'objet dans openscad, j'appuie sur la touche de fonction F5 et l'importation est automatique !

<img width="392" height="231" alt="image" src="https://github.com/user-attachments/assets/1bc25eb4-6b86-422d-a03e-cd2b86d3377b" />

Mais les dimensions du tube en haut ne sont pas bonnes : il me manque presque rien ; je réalise un "rabot" pour le mettre à la bonne dimension

module rabot() { difference() {
cylinder(h = 20, r = 120/2, center = true);
cylinder(h = 20, r = 80/2, center = true); } } rabot();

<img width="357" height="223" alt="image" src="https://github.com/user-attachments/assets/e795820b-2009-4f44-ac2d-b5df0ba31b28" />

Openscad "enlève" l'exces de matière ; voici le code 

<img width="533" height="218" alt="image" src="https://github.com/user-attachments/assets/a6a7f0d3-6f99-4d51-af16-a349520db70d" />

Impression de la pièce 

<img width="768" height="569" alt="image" src="https://github.com/user-attachments/assets/656e6163-2c99-45f4-88f1-768a061eb1ca" />


https://github.com/arnaudrco/exemples/blob/main/rabot.stl

# Couture

Pas facile à avoir la bonne taille de bouton ; il est rapidement imprimé en 3D ; 3 lignes Openscad et je visualise immédiatement mon bouton

<img width="355" height="293" alt="image" src="https://github.com/user-attachments/assets/1b860786-171a-4688-abbd-d961637930e1" />

module bouton() { 
    trou=6;
    difference() {
cylinder(h = 3, r = 25/2, center = true);
union() { translate([0,trou,trou] ) cylinder(h = 50, r = 5/2, center = true); translate([0,-trou,-trou] )cylinder(h = 50, r = 5/2, center = true); } } } bouton();

Les bords du boutons sont trop durs ? J'ajoute simplement une sphère pour adoucir les bords du bouton avec une [somme de minkowski](https://github.com/anumby-source/jouets/wiki/Math) ; amusant ?

minkowski() {
	bouton();
	sphere(1);
};

<img width="366" height="296" alt="image" src="https://github.com/user-attachments/assets/64af2921-9a0c-482a-b561-a2048fd19d30" />


# Des outils libres

Un objet réalisé à partir d'un programme ? De nombreux outils peuvent le faire : FreeCAD, OpenSCAD, CADQuery ... Suivez le guide du logiciel libre de modeleur

# Réalisation 5 minutes

C'est une sorte de grosse rondelle bizarre pour une rambarde ; j'ai besoin d'un gros cylindre pour la rondelle un petit pour faire le trou de la vis, et une cavité pour faire passer l'attache ; j’appuie sur F5 pour voir le résultat grossier, F6 pour le rendu et F7 pour exporter en STL. Incroyable ?


<img width="920" height="405" alt="image" src="https://github.com/user-attachments/assets/514c779d-f48c-4eea-be36-0241f3d55256" />

module rambarde()
{
    difference() {     
        cylinder(h = 20, r = 20, center = true);     
      union() {
        translate([0,10,10] ) cube([50, 10, 10], center = true);
 cylinder(h = 50, r = 5, center = true);
      }
    }
}
[rambarde](https://github.com/arnaudrco/exemples/blob/main/rambarde.scad)();

fichier [STL](https://github.com/arnaudrco/exemples/blob/main/rambarde.stl) et sa visualisation

<img width="1166" height="583" alt="image" src="https://github.com/user-attachments/assets/03342108-9d97-4dbc-bf77-c8241ef13f5a" />

Avec 2 variables vis pour la vis et tige pour l'écartement de la tige :

module rambarde() { 
    vis=6;
    tige=4;
    difference() {
cylinder(h = 12, r = 25/2, center = true);
union() { translate([0,tige,tige] ) cube([50, 10, 10], center = true); translate([0,-vis,-vis] )cylinder(h = 50, r = 5/2, center = true); } } } rambarde();

# Partager des compétences et des réalisations

Vous avez réalisé un beau projet et vous voulez le partager pour aider les autres ? 

Partager des réalisations à [Bures](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D), Gometz, [Orsay](https://github.com/arnaudrco/exemples/wiki/Impression-3D), 

[article](https://www.repaircafe-orsay.org/impression-en-3d/) Comment réparer des appareils lorsque les pièces sont introuvables ? Un blender en panne , un mixeur ou une tronçonneuse : il suffit quelquefois d’une seule pièce pour que l’appareil devienne inutilisable

La modélisation n'est pas aisée souvent ; Openscad est un exemple de logiciel ancien mais efficace pour paramétrer un roulement à n billes ou un chandelier à n bougies !

# Impression 3D avec Openscad

J'ai eu du mal à installer Fusion360 : la version gratuite est limitée dans le temps, il faut donner son téléphone obligatoirement, le téléchargement est important ; par contre je me suis très vite amusé avec Openscad, la bibliothèque est fournie et une version en ligne existe

<img width="607" height="270" alt="image" src="https://github.com/user-attachments/assets/77c9ac66-cba5-4590-a120-a432fe581310" />

sudo apt-get install openscad

24 Mo à télécharger

https://openscad.cloud/openscad/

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

Le chandelier à n branches est dans le menu fichier>exemple>parametric ; amusez vous à programmer une [hélice](https://mastering-openscad.eu/buch/example_10/) 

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

# [Tinkercad](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D-Tinkercad)

avec [Tinkercad](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D-Tinkercad) je peux aussi programmer en scratch 

# [CadQuery](https://github.com/CadQuery/cadquery?tab=readme-ov-file)

CadQuery est très similaire ; il se programme en Python

     python3 -m pip install --upgrade pip

     pip install cadquery

<img width="595" height="392" alt="image" src="https://github.com/user-attachments/assets/ef256976-d96e-4847-b9e4-c9c3719dfbdf" />

# formes multiples

## convexe

Dessinons 3 objets

<img width="252" height="293" alt="image" src="https://github.com/user-attachments/assets/b7036962-da56-4b11-a671-21f8e84aeacb" />

cube(10,center=true);
  translate([10,0,0] ) sphere(10);
  translate([20,0,0]) cube(10,center=true);

forme englobante ( convexe )

<img width="304" height="272" alt="image" src="https://github.com/user-attachments/assets/65a9f10d-8c2d-4ac7-93f4-832de7e7fed7" />

hull(){ cube(10,center=true);translate([10,0,0] ) sphere(10);translate([20,0,0]) cube(10,center=true); };

## Utiliser des enfants 

Comment faire pour une collection d'objets ? j'utilise "children"

<img width="408" height="329" alt="image" src="https://github.com/user-attachments/assets/db308890-f17a-4bf3-afee-112b7a068f7b" />

<img width="623" height="186" alt="image" src="https://github.com/user-attachments/assets/add7d653-ee61-44ca-a3e1-8da2dbf66694" />

serial_hull() { cube(10,center=true) ; translate([10,0,0]) cube(10,center=true);translate([20,0,0]) sphere(10);translate([30,0,0]) cube(10,center=true);translate([40,0,0]) cube(10,center=true);};

## extrusion

Une vis semble compliquée à réaliser ? Je crée un cube, je le tourne de 360° en montant : c'est magique !

<img width="198" height="165" alt="image" src="https://github.com/user-attachments/assets/6da9d4d8-8685-484c-8f51-76f6213d4679" />

   linear_extrude(10,twist=360) square(10,center=true);

## aller plus loin

[children](https://www.tridimake.com/2014/11/how-to-use-openscad-4-children-and.html?m=1)

<img width="280" height="230" alt="image" src="https://github.com/user-attachments/assets/02ebe12e-4b8c-4060-b3eb-9657a951ebf9" />


Voir plus [Impression](https://github.com/arnaudrco/exemples/wiki/Impression-3D)-3D


