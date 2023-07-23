8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Un jouet cassé ou sans télécommande ? cela ne fait pas peur aux réparateurs ! Celui la est même programmable comme une tortue 

https://github.com/arnaudrco/exemples/assets/90700891/28a647cd-d9b8-4134-b166-9efe81cab306

Réparation d'une voiture sans télécommande sans fil

![image](https://github.com/arnaudrco/exemples/assets/90700891/e6220737-0ff5-4744-99db-adecd962cb2d)

Comment ensuite passer d'un creuseur de tombe à une tortue programmable ?

![image](https://github.com/arnaudrco/exemples/assets/90700891/6a712b48-c0b2-4aec-a137-be171fd42e0f)

Voici le jouet Grave Digger en cours de reconstruction

![image](https://github.com/arnaudrco/exemples/assets/90700891/04afefdd-31fe-439c-981d-eec1c6331f2d)

Pas facile d'accéder à l'ampli moteur d'origine, le circuit intégré réalisant un pont en H ; j'ai préféré refaire une carte séparée en soudant les 2 fils d'alimentation et les 4 fils de commande moteur+ direction en gris 

Installation d'une carte d'amplification pour les moteurs l9110

![image](https://github.com/arnaudrco/exemples/assets/90700891/96a5c5d2-35e0-453a-8084-93949585c9d8)

code à 4 boutons avec les flèches de direction [ici](https://github.com/arnaudrco/exemples/blob/main/board-IR-digger-count/board-IR-digger-count.ino) qui mémorise le nombre de boutons appuyés. Après les essais de Maxence 5 ans, j'ai ajouté à sa demande un code à 6 boutons OK pour arrêter le moteur et marche arrêt pour économiser les piles [ici](https://github.com/arnaudrco/exemples/blob/main/board-IR-digger-count/digger-sleep/digger-sleep.ino) 

# modèle programmable

Maxence a joué avec un ancien jeu "mon robot". Comment faire la même chose sans fil ?

![image](https://github.com/arnaudrco/exemples/assets/90700891/b32497da-238f-4b06-ae6b-93d3b86adb4a)

J'ai commencé à refaire un programme avec geotortue https://rpibor.marelle.org/2023/04/24/geotortue/

![image](https://github.com/arnaudrco/exemples/assets/90700891/14276fe1-423d-4580-b090-5119a1cc6c71)


modèle PROGRAMMABLE [ici](https://github.com/arnaudrco/exemples/blob/main/board-IR-digger-count/digger-2-telecommandes-programme/digger-2-telecommandes-programme.ino)

![image](https://github.com/arnaudrco/exemples/assets/90700891/779f374e-7df6-478a-a541-6c6fa86d5bf8)

* Le digger a un moteur pour les roues et une commande de direction pour tourner à droite ou à gauche
* les touches de direction activent le moteur ou les roues suivant une durée countM (avant/arrière) ou count D (droite/gauche)
* le programme enregistre les touches

Amusez vous à monter des jouets ! Vous trouverez dans [jouets](https://github.com/anumby-source/jouets/wiki) les fichiers pdf avec des explications sur les montages et les [codes](https://github.com/arnaudrco/exemples)


