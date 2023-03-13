# Le capteur du Caméléon

le code est [ici](https://github.com/arnaudrco/exemples/tree/main/cameleon)

![image](https://user-images.githubusercontent.com/90700891/224770667-7d181406-6d98-4a02-af75-57499dcfe32d.png)

Je réalise une sortie directe des données RGB fournie par le capteur sur une LED multicolore

![image](https://user-images.githubusercontent.com/90700891/224771317-b89e6d59-30d8-4501-b16a-8747a1c04e4a.png)

# 3 méthodes pour trier les couleurs

Les couleurs en sortie directe sont peu visibles à l'oeil : la LED donne une lumière blanche juste un peu teintée et les couleurs sont fades mais nous pouvons les améliorer !

![image](https://user-images.githubusercontent.com/90700891/224771580-754c34c5-f320-457c-b3e3-fb247bd742d5.png)

## Utilisation de la fonction Gamma pour corriger les couleurs 

![image](https://user-images.githubusercontent.com/90700891/224771908-30802e3e-c152-4bc0-88a0-c44330f39b4a.png)

## Utilisation de la température de couleur

![image](https://user-images.githubusercontent.com/90700891/224772122-ad22add7-24d6-4f8d-b06b-d81043ffe0be.png)

Suivant la sortie « ct » du capteur TCS 34327 : allumage des LEDs suivant les couleurs de l’arc en ciel

## Utilisation de l’algorithme "K plus proches voisins"

![image](https://user-images.githubusercontent.com/90700891/224772473-b870b204-937c-40de-8f43-c6516955d17b.png)

Les trois couleurs sont normalisées à 1

R + B + V = 1





Présentation sur https://github.com/arnaudrco/exemples/blob/main/cameleon/read-me-cameleon.pdf