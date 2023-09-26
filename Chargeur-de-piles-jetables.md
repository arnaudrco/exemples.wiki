8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

![image](https://github.com/arnaudrco/exemples/assets/90700891/5f86de23-b9ad-4dc3-b723-a82d7cba6403)

Il existe des  ; le mien était en panne ; j'ai cherché le réparer 

![image](https://github.com/arnaudrco/exemples/assets/90700891/8de51f17-b3f1-4283-871d-038a5cb2e84b)

# méthode

La méthode de "régénération" est par impulsion de charge pendant 50 ms à 100 mA, puis une décharge de 2 ms à 50 mA.
La tension de la pile en charge est moyennée sur les 32 mesures. La quantité d'énergie est calculée en tenant compte des impulsions et des ratios charge/décharge.

* 5*32 = 160 cycles en 10 secondes.
* une lecture de la tension sans charge
* une lecture de la tension avec un débit de 50 mA.

la résistance interne donne une indication de la "santé" de la pile ( < 3 ohms ) .


# référence

https://github.com/kotec-le-raleur/regenerateur_pile_alcaline

