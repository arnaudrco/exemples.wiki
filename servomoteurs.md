les  [servomoteurs](http://www.lirtex.com/fr/robotics/servo-motors-information-and-control) sont controlés par une longueur d'impulsion de 1 ms à 2 ms pour parcourir un angle de 0 à 180°

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo-fonctionnement.png)

Des appareils spécifiques fournissent des testeurs de servomoteurs mais un simple générateur de fréquence avec une fonction "duty" fait l'affaire ! 

avec le générateur de fréquence réglé sur 50 Hz et une longueur d'impulsion de 5% à 10% de la période "duty" 

avec une fréquence de 50 Hz la période est de 20 ms

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo.png)

Mais un générateur de fréquence sans la fonction "duty" fait l'affaire ! Nous pouvons nous amuser à ajouter un compteur CD 4017 en reliant le générateur et l'entrée horloge (CLK)

avec une fréquence de 500 Hz la période est de 2 ms soit pour 10 impulsions les 20 ms de notre précédent générateur

![4017](https://github.com/arnaudrco/exemples/blob/main/servo/servo-4017.png)

avec un générateur de fréquence réglé sur 500 Hz et le compteur qui divise par 10  

![servo-10](https://github.com/arnaudrco/exemples/blob/main/servo/servo-10.png)

Avec un module esp nous montons une [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture) 
