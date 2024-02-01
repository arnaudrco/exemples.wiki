Réparation de vélo [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# donner la priorité aux mobilités douces 

Vous avez le droit de voter ? Vous avez la chance de pouvoir vous exprimer ? alors faites le ! Je pensais qu'il fallait donner la priorité à la voie cyclable le long de l'Yvette ; le passage piéton a été coupé à Villebon et déplacé dans une zone dangereuse au profit des voitures "pour notre sécurité" annonce les pancartes ; j'ai protesté ; l'association mdb a protesté ; j'ai créé un wiki pour [Changer-les-usages](https://github.com/arnaudrco/visio/wiki/Changer-les-usages)

![image](https://github.com/arnaudrco/exemples/assets/90700891/a1613ce9-6097-436f-a768-81763bc86dd8)

"Suite à la pose des barrières bloquant l’ancienne traversée, sur laquelle aucun accident grave ne s’était jamais produit, malgré nos multiples courriers aux maires successifs de Villebon, au président du conseil départemental, à ses services et à l’agglomération, malgré nos propositions d’aménagement, malgré vos 1000 signatures sur la pétition, malgré une grosse centaine de personnes il y a un an pour protester contre cet aménagement, malgré une rencontre sur le terrain avec les différents acteurs en juin 2022, rien n’a bougé" [source](https://mdb-idf.org/accident-mortel-a-villebon-yvette/)

# Batterie de vélo électrique

 Une batterie c'est un assemblage de cellules d'accumulateurs. 
Il suffit qu'une des cellules soit usée ou abîmée pour que la batterie ne fonctionne plus. 
Sur les batteries Lithium Ion récentes on trouve un module électronique de surveillance (BMS) des courant, tension et température. 
A vérifier aussi: s'il est HS la batterie devient inutilisable.

Si toutes les cellules ont la même tension, c'est bon signe. 
Elles se chargent et se déchargent bien ensemble. 
On peut vérifier le BMS dans ce cas, et aussi les soudures entre les cellules. 
Avec un voltmètre aux bornes de la batterie, avant le BMS on doit lire entre 3.4 V à 4.2 V x ( nombre de cellules en série). 
Si c'est le BMS qui bloque, on doit trouver presque rien à la sortie (qui s'appelle souvent P-) en mesurant par rapport au + batterie (fil rouge).

ne pas recharger la batterie, pour mieux voir les différences de tension entre cellules à l'usage
séquence : 
 * démontage batterie, 
 * mesure des cellules 
 * remplacement total ou partiel après analyse.  Partiel est souvent suffisant

Le BMS se comporte come un interrupteur sur la sortie négative (-) de la batterie. 
Il surveille les courants d'entrée et sortie de la batterie. 
Et les tensions de chaque cellule, aussi la température par une ou plusieurs sondes. 
Donc c'est un fonctionnement normal de couper le circuit (via des MOSFET de puissance) en cas de courant trop élevé. 
Même chose si la tension baisse en-dessous du seuil pendant un appel de courant. 
A la coupure de courant la tension en sortie de batterie doit remonter. 
Le fonctionnement décrit s'explique peut-être par une cellule abîmée, 
qui se charge et se décharge à des valeurs inférieures aux normales (qui sont programmées dans le BMS selon la chimie des cellules, Lithium-Ion, LiFePo4). 
A vérifier si c'est faisable les 16 tensions aux bornes de chaque bloc de 6 cellules parallèles. Par exemple sur les arrivées des 17 fils fins du BMS.


pour reprendre l'ensemble dans l'ordre:
- vérifier chargeur : pour 10S (10 cellules en série) , il doit fournir une tension de 42V minimum, y compris (surtout) en charge
- vérifier BMS: bon câblage de toutes les équipotentielles, et des soudures sur les points "chauds" ( P-, B-)
- batterie: avant de tout casser c'est sûrement plus simple de faire débiter du courant à la batterie et mesurer pendant la décharge chaque étage de la série:
* il y a probablement une ou "quelques" cellules qui vont voir chuter leur tension avant les autres, pas besoin de démonter les autres...

# Journée repair vélo 

dimanche 28 mai 2023 au stade municipal d'Orsay

une journée repair vélo est en préparation avec la Mairie d'Orsay, MDB et Orsay en transition. Elle aura lieu le dimanche 28 mai au stade municipal dans le cadre de la semaine de la mobilité. Comme à chaque fois, nous assurerons la réparation des vélos et MDB proposera de graver les vélos pour 10 euros.


# Maison Audiberti à Palaiseau


![image](https://user-images.githubusercontent.com/90700891/231092560-bb1eff77-cc6f-4e93-a4af-1459faf48758.png)

Journée spéciale vélo a la salle Audiberti 

nous nous sommes retroussés les manches pour une session spéciale pour les vélos.
Au programme les réparations principales restent les freins, quelques réglages de dérailleurs et gonflage de pneus, pour des cyclistes de 7 a 77ans. Au sujet des freins, il est important de les vérifier de temps en temps, et de ne pas attendre qu’il n’y en aient plus pour agir. L’opération est toute simple pour les réglages, une petite molette juste derrière la poignée de frein permet de compenser l’usure des patins de frein au fur et a mesure de leurs usures.
Pour les freins à disques cela se fait tout seul, mais il reste à surveiller l’état des plaquettes pour éviter de se retrouver sans frein et d’abîmer les disques. Voila, tout le monde est reparti en pédalant joyeusement

https://www.repaircafe-orsay.org/paques-aux-muses-et-palaiseau/

* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Ateliers SIOM](https://github.com/arnaudrco/exemples/wiki/Ateliers-participatifs-de-r%C3%A9paration)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [Micro-onde](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde)
* [Photovoltaique](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Apprentissage : reliure bois affûtage](https://github.com/arnaudrco/exemples/wiki/Apprentissage-manuel)
* [Logiciels-libres-PC](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Tour et PC portables](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
* [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)

Pour aller plus loin les ateliers [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)



## Home trainer transformé

Le cyclopower de Cyril 

![image](https://github.com/anumby-source/jouets/assets/90700891/01437098-fb79-4dfa-88c6-b71284c2819b)


http://cyclopowerv2.blogspot.com/

## Vélo d'appartement transformé

Le Vélo d'appartement transformé en générateur électrique

![image](https://github.com/anumby-source/jouets/assets/90700891/68e2ae27-f9c4-4068-a24e-2cf45e5672bc)


La progression par 5 niveaux des [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) est importante pour aborder des projets de plus en plus ambitieux. Compléter votre boite à outils avec des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs), des [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs) en utilisant des [Instruments de mesure](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures). Regarder les [Videos](https://github.com/arnaudrco/visio/wiki/Video) et montez vos propres projets pour refaire les jeux du festival [festisol](https://github.com/arnaudrco/festisol/wiki) et commencer à utiliser les nouveaux [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki). Voulez-vous nous aider à développer d'autres applications ? Commencez un peu de code [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki), participez au [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) ou pour construire des [jouets](https://github.com/anumby-source/jouets/wiki) Anumby


