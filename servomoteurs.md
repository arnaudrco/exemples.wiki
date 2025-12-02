8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Ce n'est pas facile de passer de l'idée à la réalisation ; actionner un servo moteur ou mettre en route un appareil électrique se fait sans problème avec un interrupteur qui est un simple transistor  ! Avec un module esp nous montons une [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture) . Avec un module [mpu9250](https://github.com/anumby-source/jouets/tree/main/mpu9250-servomoteur) nous avons un servomoteur asservi en angle 

# Interrupteurs 

Les micro contrôleurs ont des tensions très faibles et ne peuvent pas commander des moteurs ou des fortes lampes ; il existe des familles de transistors magiques qui commutent de très forts courants avec une entrée ne réclamant aucune puissance ; découvrons les MOSFETs !

<img width="334" height="151" alt="image" src="https://github.com/user-attachments/assets/068d26ce-7246-4ec7-9cc6-47fd499fa031" />

un transistor MOSFET sert d'interrupteur pour du courant continu : N ou P suivant la polarité


<img width="264" height="191" alt="image" src="https://github.com/user-attachments/assets/332edd6f-c8de-4b10-9f9b-2083a044ffdf" />

## Interrupteur solaire

Voir la réalisation dans [éclairer-un-chemin-de-nuit](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie#batterie-pour-%C3%A9clairer-un-chemin-de-nuit) sans secteur 220 V 

La tension d'entée est de 24 volts ; pour le test j'ai pris 2 ampoules de 12V en série ; réalisation sur une plaquette sans soudure avec un transistor MOSFET et une résistance photovoltaique :

<img width="253" height="182" alt="image" src="https://github.com/user-attachments/assets/30b45f07-2f58-4310-9d1e-edc594224e81" />

Une petite plaque epoxy sert de support. La resistance sensible à la lumière est à droite 

<img width="722" height="405" alt="image" src="https://github.com/user-attachments/assets/9b923ae9-5f95-42f0-b6cd-f1770879eec1" />

## Schéma électrique

<img width="361" height="413" alt="image" src="https://github.com/user-attachments/assets/15a0181e-c18f-41e6-8d10-3f8824e3caa8" />

Un potentiomètre de 100 K ohms règle la sensibilité à la lumière ; le montage a été réalisé dans une boite hermétique. Merci Étienne pour le schéma simplifié 

## commande de moteur

<img width="360" height="247" alt="image" src="https://github.com/user-attachments/assets/3a2198e0-95d0-4b84-9a30-342995f8b862" />

Les moteurs sont très intéressants avec une commande de hachage  appelée PWM : le cours d'électricité donne une belle illustration des modes de fonctionnement pour faire varier le régime

<img width="650" height="518" alt="image" src="https://github.com/user-attachments/assets/bbb9f4b5-32bf-453a-ac04-427fc759b211" />

# servomoteurs

les  [servomoteurs](http://www.lirtex.com/fr/robotics/servo-motors-information-and-control) sont controlés par une longueur d'impulsion de 1 ms à 2 ms pour parcourir un angle de 0 à 180°

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo-fonctionnement.png)

Des appareils spécifiques fournissent des testeurs de servomoteurs mais un simple générateur de fréquence avec une fonction "duty" fait l'affaire ! 

Réglons le générateur de fréquence sur 50 Hz et une longueur d'impulsion de 5% à 10% de la période "duty" 

Avec une fréquence de 50 Hz la période est de 20 ms, et le niveau à l'état haut 5% à 10% de 20 ms soit 1ms à 2ms, exactement ce que nous voulions !

![servo](https://github.com/arnaudrco/exemples/blob/main/servo/servo.png)

Mais un générateur de fréquence sans la fonction "duty" fait l'affaire ! Nous pouvons nous amuser à ajouter un compteur CD 4017 en reliant le générateur et l'entrée horloge (CLK)

avec une fréquence de 500 Hz la période est de 2 ms soit pour 10 impulsions les 20 ms de notre précédent générateur. en faisant varier la fréquence de 500 Hz à 1000 Hz nous retrouvons nos impulsions de 2ms à 1ms !

![4017](https://github.com/arnaudrco/exemples/blob/main/servo/servo-4017.png)

Montage avec un générateur de fréquence réglé sur 500 Hz et le compteur qui divise par 10  

![servo-10](https://github.com/arnaudrco/exemples/blob/main/servo/servo-10.png)

Les possibilités sont nombreuses pour apprendre la logique et créer de nouveaux montages : avec un compteur, nous créons une séquence de commande de 6 moteurs  avec un seul fil !

![sequence](https://github.com/arnaudrco/exemples/blob/main/servo/servo-seq.png)

avec un module arduino et un joystick, nous commandons 2 servo-moteurs

![joystick](https://github.com/arnaudrco/exemples/blob/main/servo/servo-joystick.png)

[accès au code pour générer une séquence de commande](https://github.com/arnaudrco/exemples/tree/main/servo)

Avec un oscilloscope, la séquence de commande est en haut en jaune. Pour réaliser une commande sans fil, nous branchons la commande sur l'entrée d'un emetteur. Pour le récepteur nous avons  ajouté un condensateur qui se décharge à chaque nouvelle impulsion représenté en bleu. C'est une capacité 47 nF avec une résistance de 100 Kohms qui commande la synchronisation avec la pin MR (master reset pin 15) de notre 4017 à chaque nouvelle trame de 20ms.

![signal](https://github.com/arnaudrco/exemples/blob/main/servo/servo-signal.png)

Avec un module esp nous montons une [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture) 

Avec un module mpu9250 nous avons un servomoteur asservi en angle [ici](https://github.com/anumby-source/jouets/tree/main/mpu9250-servomoteur)


Aller plus loin en réalisant des instruments de [mesure](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)

1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
