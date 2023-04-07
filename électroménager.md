électroménager [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Les objets réparés sont répertoriés dans notre application libre kawapp : les appareils électroménagers arrivent en tête ! 

![image](https://user-images.githubusercontent.com/90700891/230577466-baf0453d-b84e-482e-968a-e0ac81e26ac6.png)

# Petit électroménager de faible puissance

## Blender

dans l'application libre fabriqué par le Repair Café d'Orsay (kawapp) les pièces détachées à commander sont toutes répertoriées et c'est une mine de renseignements 

![image](https://user-images.githubusercontent.com/90700891/230578070-fb918d15-6aa8-4e10-9b1a-30d4989a74bf.png)

Réparation d'un blender : il a fallu sortir l'axe avec un arrache moyeux, dézinguer les restes de roulements et du joint, prendre les côtes , commander les pièces 

![image](https://user-images.githubusercontent.com/90700891/230579035-485bda3a-4258-4cf5-87ad-d71c18e150a8.png)

voilà le résultat

![image](https://user-images.githubusercontent.com/90700891/230425515-f65e781b-6836-4808-a84a-0989ef556dea.png)

article dans le blog [ici](https://www.repaircafe-orsay.org/1360-2/)

## petits moteurs

###  Condensateurs de filtrage

Ces condensateurs sont identifiés comme étant soit de classe X (placé entre phase et neutre), soit de classe Y (placé entre phase et terre), et suivi d'un chiffre qui indique la tension maximum impulsionnelle :
- X1 supporte une pointe de 4 kV max
- Y1 supporte une pointe de 8 kV max
- X2 supporte une pointe de 2,5 kV max (généralement ce sont ceux qui équipent nos machines)
- Y2 supporte une pointe de 5 kV max
Ils ont aussi une tension de service, généralement 250 ou 275V. Autant choisir la tension la plus élevée si elle est disponible.

Donc en cas de remplacement, il est essentiel de remplacer ces condensateurs par un composant de même classe X ou Y selon sa position.

Cf les recommandations du site pour les condensateurs de filtrage https://forum.system-cfg.com/viewtopic.php?t=8499 

![image](https://user-images.githubusercontent.com/90700891/224280626-0ab97a69-bd58-4c20-b049-77ff8bd8594e.png)


## Pèse personne

Radio, pèse personne, appareils à moteur sont souvent facilement réparables
 
![image](https://user-images.githubusercontent.com/90700891/212872339-c8125de9-b869-46c4-ab2b-18477c6f683e.png)

Les piles restants dans les appareils coulent et abîment les connecteurs. Pour ce pèse personne en panne, nous avons trouvé des contacts oxydés et ajouté un cable électrique https://www.repaircafe-orsay.org/pese-personne-en-panne/

![image](https://user-images.githubusercontent.com/90700891/212870512-b70d239a-9e80-4f86-9a73-1ec30a59bb12.png)

Les boutons poussoirs d'une radio ne fonctionnent plus et on ne peut plus changer de station.  C'est gênant ! Les piles ont coulé à l'intérieur de l'électronique. Avec une pompe à dessouder, cet interrupteur poussoir a été démonté et changé. La radio remarche !

## extracteur de jus

voir le récit de la réparation sur https://www.repaircafe-orsay.org/reparations-reussies-au-proto-204/

![image](https://user-images.githubusercontent.com/90700891/214869531-f6560ea6-968a-4536-b9c0-cf8ce67fcf30.png)

# Petit électroménager de forte puissance

## Fer à repasser

Des appareils de forte puissance fonctionnent à haute température 

Après démontage, la panne électrique est très visible

![image](https://user-images.githubusercontent.com/90700891/216788498-a0cc8bac-f194-4b31-a76a-4f28a9556513.png)

Les contacts sont réparables ; avec une brosse métallique ou une lime en papier emery l’oxydation est nettoyée. la soudure ne tient pas à la chaleur : la cosse doit être refermée autour du fil

![image](https://user-images.githubusercontent.com/90700891/216769839-d0c5f01a-1d8e-48cc-b8d4-2c6435f7d378.png)

## Grille pain

https://www.repaircafe-orsay.org/il-ny-a-pas-dage-pour-se-lancer/

![image](https://user-images.githubusercontent.com/90700891/216788617-96def5f2-af1a-4a93-936a-0f915210f614.png)

La panne était dans la carte de commande de l'électro aimant pour remonter les grilles automatiquement.

![image](https://user-images.githubusercontent.com/90700891/218266507-fecdb7b4-7edd-4d9f-932f-d561dbf3c395.png)



# Gros électroménager 

## radiateur électrique

Sous tension, l'afficheur clignote et affiche 16.02. Le problème est connu. Résolu par le remplacement d'un condensateur 470 nF, écartement des pattes de 22,5 mm (ex : 0,47 µF Wima mkp x2 305V). 

![image](https://user-images.githubusercontent.com/90700891/229291440-84ec69dd-0644-4d4b-ba5a-de075d4b8e00.png)

un simple condensateur à l'intérieur du radiateur à changer et il remarche !

![image](https://user-images.githubusercontent.com/90700891/229291227-502d31bf-9b07-4b76-b59f-4e10f2475019.png)

Le condensateur (cercle rouge) est plus résistant (450 V) mais plus gros : il a été soudé sur l'autre face du contrôleur électronique


## Téléviseur

Un écran noir, un écran qui clignote ? c'est une panne fréquente ; l'allumage de l'écran a été réparé après démontage, vérification des tensions, nettoyage des connecteurs ... et il est reparti !

![image](https://user-images.githubusercontent.com/90700891/211190459-9aa3ceda-45ac-4d67-be19-3580373a665f.png)


vidéo ici https://user-images.githubusercontent.com/90700891/211190307-4c5a53ae-b291-470a-bbc1-5d39c8396f47.mp4


## Moteurs

 De nombreuses pannes sont souvent dues à de simples composants comme un condensateur de démarrage pour un moteur

![image](https://user-images.githubusercontent.com/90700891/206097985-46f4cb8c-18a6-4ac0-a2ad-a562ab60ab2c.png)

## micro onde

![image](https://user-images.githubusercontent.com/90700891/206099159-cc2facea-7a9c-402b-af17-3ff4133ffe48.png)

# Four encastrable

Comment réparer du gros électroménager ? le diagnostic est réalisé à distance ou sur place

https://www.repaircafe-orsay.org/reparer-un-four/

## Lave vaisselle

![image](https://user-images.githubusercontent.com/90700891/226207181-30329919-b71c-480e-8183-fe75a0c21595.png)

Réalisée à l'aide de Thierry de Verrière le Buisson

- Du jour au lendemain, sans signe annonciateur, notre lave-vaisselle s'est mis à provoquer des coups de bélier, répétitifs, dans les canalisations d'eau et il n'atteint plus la phase de lavage (pastille non libérée).

- L'échange du débitmètre a permis de remédier à la panne du lave vaisselle (remplissage /vidange en continu sans lancement du programme).

- Le lave-vaisselle ne démarrait pas vraiment, bouclant sans fin sur <remplissage puis vidange partiel>. Après avoir cherché sur Internet, j'ai vu que la panne était probablement due à ce débimètre : le lave-vaisselle se remplit, mais ne détecte pas ce remplissage, jusqu'à ce que la sécurité de trop plein le fasse se vider (mais pas stopper le remplissage) donc ça boucle sans fin. Une fois remplacé le débimètre, tout est rentré dans l'ordre.

Après démontage, nettoyage des tuyaux et remontage, le lave vaisselle de Thierry est reparti !

https://www.repaircafe-orsay.org/des-reparations-faciles-et-rapides/"suffit" de

liste des ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204
