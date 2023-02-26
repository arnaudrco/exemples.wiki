# Montage avec inductance (Buck)

Pour aller plus loin, nous allons regarder les convertisseurs (Step-down converter ou Buck)

![image](https://user-images.githubusercontent.com/90700891/216953172-c5466d5e-94c0-483b-a64a-31f8c9e43d60.png)

la tension augmente fortement : 30 V pour la sortie de la self 0.03 mH sur une résistance de 670 ohms sans filtrage de sortie 

![image](https://user-images.githubusercontent.com/90700891/220694352-0247bbb5-2b7f-49e2-b709-857fa983d474.png)


Il existe des circuits pour réaliser des conversions buck

![image](https://user-images.githubusercontent.com/90700891/218255072-b9b3cda7-3cd0-46f9-bd7f-2f7cfb265144.png)

Je simule le circuit LT1243 sous LTSpice

![image](https://user-images.githubusercontent.com/90700891/218255013-c84e126d-390f-4f92-9983-f0995573b7b9.png)

LT1243 se trouve dans la librairie https://github.com/evenator/LTSpice-Libraries et le code LTSpice [ici](https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation/PWM/PWM_(Buck))

la difficulté avec les PV est qu'il faut adapter le courant de sortie à l'entrée ; les PV sont complètement dépendants de l'ensoleillement ; je vais commencer par un simple switch piloté par PWM avec une self de récupération


![image](https://user-images.githubusercontent.com/90700891/216913492-3e6680f0-a3d1-4d0d-8e92-01e5cd219734.png)