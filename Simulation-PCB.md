Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

# par IA

<img width="831" height="655" alt="image" src="https://github.com/user-attachments/assets/02c28dd1-02b3-40e2-8461-e5e166b077a9" />

réalisation 3D

<img width="736" height="544" alt="image" src="https://github.com/user-attachments/assets/95b47fae-b610-4393-9106-c2cb4be2b787" />

commentaire de Franco : création d'un circuit imprimé en partant d'un prompt. Schéma créé, PCB créé, boîtier 3D créé et il te donne tous les fichiers. Je contrôle le DRC et surprise ! Très peu d'erreurs. Je poursuis le contrôle. Bref, l'IA est entrain de révolutionner le métier de la conception de PCB.

source https://platform.claude.com/docs/en/models/fable-5-2/overview

# avec l'outil d'un fabricant 

Pas simple à utiliser JCLPCB pour moi ; j'ai du mal avec les tutos et la version en ligne a une interface différente en hors ligne  ; pour ajouter un composant il faut cliquer sur 

<img width="520" height="88" alt="image" src="https://github.com/user-attachments/assets/f05e0eb4-7efb-4e70-b6a9-0a10aa43caff" />

j'ai trouvé ma référence

<img width="301" height="168" alt="image" src="https://github.com/user-attachments/assets/3786888b-4b63-4ec0-93da-e371e6265a6f" />


raccourcis

<img width="479" height="498" alt="image" src="https://github.com/user-attachments/assets/ae49bf3b-599d-4124-8ea4-f11237737cd1" />



Un générateur de signaux est fourni dans les exemples 

<img width="406" height="309" alt="image" src="https://github.com/user-attachments/assets/733076d1-34ae-4833-9cc5-fd71809f5380" />

Tout parait simple avec IA

Voici une méthode simple pour créer un PCB avec une prise USB‑C dans EasyEDA :

    Créez un projet dans EasyEDA, puis ouvrez le schéma.
    Ajoutez une prise USB‑C depuis la bibliothèque. Vérifiez soigneusement son empreinte et le brochage dans sa fiche technique : les modèles USB‑C ne sont pas tous identiques.
    Ajoutez les composants nécessaires selon votre usage :
        Alimentation 5 V uniquement : placez une résistance de 5,1 kΩ entre CC1 et GND, et une autre entre CC2 et GND pour annoncer un appareil consommateur.
        Données USB 2.0 : reliez D+ et D− aux pistes correspondantes du connecteur. Suivez les recommandations de routage du fabricant pour l’impédance et la longueur des pistes.
        Ajoutez, si nécessaire, une protection ESD et un condensateur de découplage près de l’alimentation.
    Reliez toutes les broches inutilisées ou à laisser en l’air conformément à la fiche technique — ne vous fiez pas uniquement au symbole EasyEDA.
    Lancez la vérification électrique (ERC), puis passez au PCB avec Convert to PCB.
    Dans l’éditeur PCB, placez la prise au bord de la carte, routez les pistes, ajoutez le plan de masse et vérifiez les règles de conception (DRC).
    Contrôlez le PCB en vue 3D et comparez l’empreinte à la fiche technique avant de commander ou fabriquer la carte.

## EasyEDA

outil en ligne

    https://easyeda.com/editor

<img width="1004" height="867" alt="image" src="https://github.com/user-attachments/assets/f9936e47-68e5-4eea-b0fb-c2db1fdcabee" />

    Créer un projet
        Ouvrez EasyEDA et créez un projet, puis un nouveau schéma.
        Donnez au projet un nom clair et choisissez l’espace de travail adapté (en ligne ou application de bureau).

    Dessiner le schéma
        Placez les composants depuis la bibliothèque.
        Reliez leurs broches avec l’outil de câblage, puis ajoutez les alimentations et les étiquettes de nets.
        Vérifiez les références et les valeurs des composants. Lancez le contrôle électrique (ERC) et corrigez les erreurs importantes.

    Associer les empreintes
        Pour chaque composant, vérifiez que l’empreinte correspond bien au boîtier réel : dimensions, nombre et espacement des broches.
        Si nécessaire, choisissez ou créez une empreinte adaptée. Une empreinte incorrecte peut rendre le PCB inutilisable.

    Passer au PCB
        Utilisez la commande de conversion du schéma vers le PCB.
        Définissez le contour de la carte et son nombre de couches, puis placez les composants en tenant compte des connecteurs, des zones de montage et des contraintes mécaniques.

    Router les pistes
        Réglez les règles de conception selon vos composants et votre fabricant : largeur minimale des pistes, espacements, vias et diamètres de perçage.
        Routez les connexions, généralement en évitant les angles aigus, puis ajoutez un plan de cuivre de masse si utile.
        Vérifiez les largeurs nécessaires pour les pistes d’alimentation ou de courant élevé.

    Contrôler et exporter
        Lancez le contrôle des règles (DRC) et corrigez les violations. Vérifiez aussi visuellement les sérigraphies, polarités, trous et dégagements.
        Exportez les fichiers de fabrication, généralement Gerber et perçages, puis contrôlez-les avant commande.


# Simulation avec Kicad

KiCAD est pratique pour faire des schémas. À partir de KiCAD v8, vous pouvez importer des schémas LTSpice dans KiCAD, ça marche plutôt bien. LTSpice est ma recommandation.

<img width="680" height="411" alt="image" src="https://github.com/user-attachments/assets/8ad81d3b-3af3-494c-ab4c-1109d69474f5" />

## dessin de schéma

Commentaire d'Etienne pour le schéma simplifié 
Pour placer les éléments : 
Tu peux faire tout le schéma en utilisant les outils de la colonne de droite.
(sinon tu peux utiliser le menu : Placer -> Tracer fil)
(ou encore la touche "w" comme wire) 

## tutos

* [tutoriels Kicad](https://github.com/anumby-source/tutoriels/blob/main/Kicad.md)

Easy & Quick EasyEDA Tutorial - USB-C Power Supply Design + Box in 2 Hours
https://www.yout-ube.com/watch?v=8RiLKnczvxs

Creating a 3D Model and Binding with EasyEDA
https://www.yout-ube.com/watch?v=Ul5CUq7Efu0

EasyEDA Full Tutorial + Create Component + Tips
https://www.yout-ube.com/watch?v=utBQqcuOt9U

Learn PCB Designing in Just 15 Minutes!
https://www.yout-ube.com/watch?v=gCwibH1YeiY

# Liens

* [LTspice](https://github.com/arnaudrco/exemples/wiki/Simulation-LTspice)


