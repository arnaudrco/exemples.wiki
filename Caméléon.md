8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

Un robot Caméléon prend toutes les couleurs suivant l'endroit où je me pose ! Il peut même suivre un parcours en reconnaissant les couleurs

![image](https://github.com/arnaudrco/exemples/assets/90700891/2daef0d9-9dca-4919-afff-40ab69bc32a7)

Un petit train utilise des codes de couleurs pour programmer des actions simples

![image](https://github.com/arnaudrco/exemples/assets/90700891/03f29aa2-5bb2-4187-b3e7-98b48a5f71f6)

Pour compléter notre [Ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que) ou pour ajouter des couleurs à un jouet : essayez le caméléon avec un arduino branché sur un capteur de couleur [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)


# Le capteur du Caméléon

le code est [ici](https://github.com/arnaudrco/exemples/tree/main/cameleon)

![image](https://user-images.githubusercontent.com/90700891/224770667-7d181406-6d98-4a02-af75-57499dcfe32d.png)

Je réalise une sortie directe des données RGB fournie par le capteur sur une LED multicolore

![image](https://user-images.githubusercontent.com/90700891/224771317-b89e6d59-30d8-4501-b16a-8747a1c04e4a.png)

# 3 méthodes pour trier les couleurs

Les couleurs en sortie directe sont peu visibles à l'oeil : la LED donne une lumière blanche juste un peu teintée et les couleurs sont fades mais nous pouvons les améliorer !

![image](https://user-images.githubusercontent.com/90700891/224771580-754c34c5-f320-457c-b3e3-fb247bd742d5.png)

## Utilisation de la fonction Gamma pour corriger les couleurs 

Le gamma peut être décrit comme la transition du noir au blanc sur un [écran](https://www.benq.eu/fr-fr/knowledge-center/knowledge/gamma-monitor.html) : en bas une transition linéaire, en haut après application d'un gamma de 2.2

![image](https://github.com/arnaudrco/exemples/assets/90700891/713f92f5-04f0-4ccd-bc2e-4886f613da90)

la fonction Gamma est traduite par une courbe 

![image](https://user-images.githubusercontent.com/90700891/224771908-30802e3e-c152-4bc0-88a0-c44330f39b4a.png)

Le gamma va donner des couleurs plus vives !

## Utilisation de la température de couleur

![image](https://user-images.githubusercontent.com/90700891/224772122-ad22add7-24d6-4f8d-b06b-d81043ffe0be.png)

Suivant la sortie « ct » du capteur TCS 34327 : allumage des LEDs suivant les couleurs de l’arc en ciel

## Utilisation de l’algorithme "K plus proches voisins"

![image](https://user-images.githubusercontent.com/90700891/224772473-b870b204-937c-40de-8f43-c6516955d17b.png)

Les trois couleurs sont normalisées à 1

R + B + V = 1

Nous allons avoir un nombre limité de couleurs soigneusement choisies !

Présentation sur [Montages caméleon avec 3 méthodes de colorimétrie](https://github.com/arnaudrco/exemples/blob/main/cameleon/read-me-cameleon.pdf)

1. [Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
1. [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Jouets à construire](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
1. [Jouets à construire pour tout petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
1. [Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)