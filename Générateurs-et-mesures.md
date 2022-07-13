Générateurs et mesures de toutes sortes : 

# champ magnétique

Un capteur de champ magnétique existe tout intégré dans la rubrique sur les capteurs [ici](https://github.com/arnaudrco/exemples/wiki/Capteurs). Mais je peux le faire aussi avec un simple circuit logique. Touche pas à ma canette ? Amusez vous à réaliser avec du matériel de récupération un détecteur de canettes métalliques  pour faire une poêle à dépolluer. Il faut une boite en carton, du fil de téléphone, une self ajustable et quelques composants récupérés sur un vieux poste de radio à transistors

https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/READ-ME.md

Nous utilisons un circuit économique CD4011 composé de 4 portes logiques "et" suivies de "non" logique 

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/4011-logique.png)

Le schéma électrique version piézoélectrique  (à brancher sur la sortie à droite) 

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/4011.png)

Le montage électrique sur une plaquette époxy

![affiche](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/champ.png)

Le montage utilise 2 oscillateurs Colpitts branchés sur une porte logique NAND d'un circuit intégré très économique CD4011

![colpitts](https://github.com/arnaudrco/exemples/blob/main/ateliers-arduino/colpitts.png)

http://schema-montage-electronique.blogspot.com/2012/09/un-detecteur-de-metaux-tres-sensible.html

# fréquences 


[avec un seul potentiometre, nous allons créer un générateur de fréquences : la position du potentiometre enregistre la gamme de fréquence  en appuyant sur la touche reset](https://github.com/arnaudrco/exemples/tree/main/AD9833-potentiometre-scan)

0 : f= 100 x valeur du potentiometre

1 : f= 1000 

2 : f= 10000 

3 : f= 100000 

![affiche](https://github.com/arnaudrco/exemples/blob/main/AD9833-potentiometre-scan/ad9833.png)

# signaux de toutes sortes

Un générateur de signaux est utile pour réparer un circuit. Les rapports entre les fréquences sont amusants à observer, ainsi que le rapport cyclique

![affiche](https://github.com/arnaudrco/exemples/blob/main/onde.png)

# courant

une alimentation de PC de récupération et voici notre générateur de tension prêt 

![affiche](https://github.com/arnaudrco/exemples/blob/main/alimentation.png)