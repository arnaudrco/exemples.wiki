8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# Utilisation 

Pour faire apparaître un signal dans la fenêtre de simulation, il faut:
    - lancer la simulation,
    - activer la fenêtre de schéma (en cliquant dans une zone vide du schéma)
    8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)- sélectionner un "net" sur le schéma (tu dois voir un symbole de type "probe", en rouge).
    - Le signal correspondant doit apparaitre dans la fenêtre ".raw".
    - ... sélectionne tous les nets que tu souhaites voir.
Et pense à sauvegarder la conf de simu:
    - activer la fenêtre de simulation (en cliquant dans une zone vide de la simulation)
    - puis file -> Save

Ci joint un exemple avec le Dview.


Note : (la fenêtre active a un cadre bleu plus foncé, la fenêtre inactive a un cadre bleu pâle)

Note 2:
Le ".inc" est générique. tu peux l'utiliser sans problème.
Pour une librairie, le ".lib" est plus précis. Mais ça marche aussi avec le ".inc".



J'utilise surtout les librairies 74HC et 74HCT que tu retrouveras ci jointes.
Comme d'habitude, les symboles (.sym) sont à placer dans la racine du projet,
et les lib dans un répertoire que tu renseigneras dans le schéma par une directive du type:
    ".lib .\Lib\74HC_v.lib"
    ".lib .\Lib\74hct.lib"

Pour le numérique, on peut améliorer la fenêtre de simulation (type analyseur logique) avec des composants de type "dview".
(= dview5, dview10, dview12) 