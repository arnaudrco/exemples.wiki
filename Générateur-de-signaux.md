8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

# Générateur de signaux

Il existe des générateurs de signaux dans le commerce ; comment réaliser pour encore moins cher un générateur avec de multiples sorties ? J'ai regardé avec plein de circuits 

<img width="374" height="314" alt="image" src="https://github.com/user-attachments/assets/7eef7753-ec48-4ca7-96bf-1ff946bbb7e8" />

## Générateur sans soudure

Le circuit [ICL8038](https://www.eleccircuit.com/mini-function-generator-circuit-using-icl8038/) coûte quelques dizaines de centimes 

<img width="563" height="300" alt="image" src="https://github.com/user-attachments/assets/17275f93-d9a5-4950-9c1c-cca76f3e3119" />

réalisation sans soudure en ajoutant une capacité et des résistances

<img width="496" height="397" alt="image" src="https://github.com/user-attachments/assets/88fb389b-f2ff-42f5-aa06-9ab491fb13c7" />

le circuit monte jusqu'à 300 KHz. La fréquence f est proportionnelle à la capacité C1 et inverse de la somme des résistances R1 + VR1

<img width="215" height="67" alt="image" src="https://github.com/user-attachments/assets/7b5cc521-8b97-4e66-b1cc-ebece53e40e8" />

Valeur de la capacité C1
* 1Hz – 100Hz	1uF
* 100Hz-1KHz	0.1uF
* 1KHz-10KHz	0.01uF
* 10KHz-100KHz	0.001uF

Brochage

<img width="258" height="250" alt="image" src="https://github.com/user-attachments/assets/694bec63-8339-4483-ac00-326b5081d513" />

Réalisation  avec soudure

<img width="524" height="440" alt="image" src="https://github.com/user-attachments/assets/0cc1c892-c2cf-4fa4-b1f8-2bd2efd10752" />

Réalisation sur planche sans soudure ; pensez à mettre un strap entre les broches ( cercle rouge ) ; j'ai remplacé la résistance de 10 Ko par un petit buzzer ( en haut à gauche ) ; avec 10 nF j'ai un son audible autour 1 KHz ;je peux en monter 3 sur la même plaque !

<img width="676" height="739" alt="image" src="https://github.com/user-attachments/assets/4c6d9b68-29c4-4181-a892-1f3ed35a3a9b" />

La FFT donne un résultat satisfaisant

<img width="443" height="474" alt="image" src="https://github.com/user-attachments/assets/ec334a52-5c97-4769-ae51-53010af127d1" />


## Générateur de basses fréquences

Il y a beaucoup de kits à monter. Le kit à base de XR2206 fournit des signaux carrés, triangles et sinus. Il est économique et facile à construire 

![image](https://github.com/arnaudrco/exemples/assets/90700891/a307789e-0bde-4d33-a970-79597ac5d183)

Test du module générateur BF xr2206  la sinusoïde a l'air d'un triangle. Et gros décalage DC . A revoir.

![image](https://github.com/arnaudrco/exemples/assets/90700891/6466c506-c7e9-4bca-b821-4cf78e0013f7)

Après correction de la résistance d'entrée, le signal est bien meilleur : Après correction la composante continue, raie 0 , reste un peu mais les harmoniques 3,4 et 5 sont bien descendues.

![image](https://github.com/arnaudrco/exemples/assets/90700891/d0bba499-e1bc-456a-b5c7-10907fec9cb2)

Le réglage THD est fixe dans le kit mais en remplaçant la résistance par un potentiomètre la forme d'onde triangle s'ajuste parfaitement

![image](https://github.com/arnaudrco/exemples/assets/90700891/94349c72-8232-4f92-a351-a009226799f8)


## Générateur de hautes fréquences


![image](https://github.com/arnaudrco/exemples/assets/90700891/23a9d19a-af51-4636-806a-b0d1949d81fb)



# fréquences 

[avec un seul potentiometre, nous allons créer un générateur de fréquences : la position du potentiometre enregistre la gamme de fréquence  en appuyant sur la touche reset](https://github.com/arnaudrco/exemples/tree/main/AD9833-potentiometre-scan)

0 : f= 100 x valeur du potentiometre

1 : f= 1000 

2 : f= 10000 

3 : f= 100000 L

![affiche](https://github.com/arnaudrco/exemples/blob/main/AD9833-potentiometre-scan/ad9833.png)

[avec un fréquencemetre, je peux augmenter la fréquence maximale. Les fréquencemètres sont limités ? Amusez vous à   lire des plus hautes fréquences ](https://github.com/arnaudrco/exemples/wiki/Proto-204#am%C3%A9liorer-un-fr%C3%A9quencem%C3%A8tre)

# signaux de toutes sortes

Un générateur de signaux est utile pour réparer un circuit. Les rapports entre les fréquences sont amusants à observer, ainsi que le rapport cyclique

![affiche](https://github.com/arnaudrco/exemples/blob/main/onde.png)

# courant

une alimentation de PC de récupération et voici notre générateur de tension prêt 

![affiche](https://github.com/arnaudrco/exemples/blob/main/alimentation.png)



Pages connexes
1. [Convertisseur-de-tension](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Générateurs-et-mesures](https://github.com/arnaudrco/exemples/wiki/Générateurs-et-mesures)
1. [Convertisseur-de-tension-:-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
1. [Math](https://github.com/anumby-source/jouets/wiki/Math)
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