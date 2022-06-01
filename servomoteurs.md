les  [servomoteurs](http://www.lirtex.com/fr/robotics/servo-motors-information-and-control) sont controlés par une longueur d'impulsion de 1 ms à 2 ms pour parcourir un angle de 0 à 180°

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo-fonctionnement.png)

avec un générateur de fréquence réglé sur 50 Hz et une longueur d'impulsion de 3% à 15% de la période 

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo.png)

Nous pouvons nous amuser à ajouter un compteur 4017 en reliant le générateur et l'entrée horloge (CLK)

![4017](https://github.com/arnaudrco/exemples/blob/main/servo/servo-4017.png)

avec un générateur de fréquence réglé sur 500 Hz et un compteur 4017 qui divise par 10  

![servo-10](https://github.com/arnaudrco/exemples/blob/main/servo/servo-10.png)

Avec un module esp nous montons une [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture) 
