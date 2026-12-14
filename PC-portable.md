8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

# Pirates

La webcam et le micro ne fonctionnait plus. Après de nombreux tests il s’est avéré que le passage du compte utilisateur en mode administrateur solutionnait une partie du problème. Reste à poursuivre les tests au prochain Repair Café pour retrouver toutes les fonctionnalités 😁

https://www.repaircafe-orsay.org/plus-que-reparer/

# Fiche de réparation 

Michel

<img width="211" height="156" alt="image" src="https://github.com/user-attachments/assets/fbf0bc92-5094-407d-9812-0f36dba56248" />

#  Apprendre à réparer les portables
voir ce tuto en 2 parties :
https://www.youtube.com/watch?v=qm0Quh45ibI
https://www.youtube.com/watch?v=s9LVZMSham4

connecteur 19V suivi d'une puce de charge (souvent ISL) qui contrôle 2 mosfets en série pour assurer l'alimentation de la ligne principale (UCC main 19V).

repérer les 2 mosfets : ils ne sont pas loin du connecteur 19V

repérer la puce de charge : elle n'est pas loin du connecteur de la batterie

il y a aussi un shunt-résistor qui peut couper la ligne principale ! Il permet de calculer le courant qui passe à travers.

la repérer (pas très loin des 2 mosfets) et la contrôler.

Sur la ligne principale, il y a ensuite la puce 5V/3V

pour la repérer, il y a 2 bobines

5 états sur les portables.

le 5V : alimentation des ports usb

le 3V : le reste
le 3V va vers le superIO en premier
superIO (SIO ou EC) : forme carrée avec bcp de pattes
elle alimente le BIOs (pas très loin)
superIO : permet le démarrage avec le bouton on/off
elle alimente le chipset (PCH) (ligne SLP S4 entre les deux)


#  cas d'un portable qui ne s'allume plus

recherche du problème : c'est le 5 V qui n'est pas délivré
https://www.youtube.com/watch?v=2witHCvRF-U

recherche du problème : c'est un des mosfets
https://www.youtube.com/watch?v=UTcYPVE4za0

recherche du problème : c'est un condensateur (2 cas)
https://www.youtube.com/watch?v=hoM02Mx_Ba4
ici, en plus du condensateur, les barrettes de RAM étaient en panne
https://www.youtube.com/watch?v=WOHNjGL3Kj8

recherche du problème et savoir si le portable est réparable
→ ne pas injecter le 19 V avant d'avoir trouver où est le court-circuit
https://www.youtube.com/watch?v=aY9RXTbFGxM

#  ajouter un refroidisseur de chipset (à partir 9 min)
https://www.youtube.com/watch?v=TOj35LnsVyk


 # la chaîne
https://www.youtube.com/@OccazoutMultimedia

# Liens

* [Logiciels-libres-PC](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [Recyclage-PC](https://github.com/arnaudrco/exemples/wiki/Recyclage-PC)
* [PC-portable](https://github.com/arnaudrco/exemples/wiki/PC-portable)
* [NVME](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
* [réparation PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)