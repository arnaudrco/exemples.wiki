8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organisation et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog 

# appel à l'aide

Bonjour,

J’habite à Orsay et mon lave-vaisselle est en panne. Je suis disponible pour passer mercredi après-midi au repair café mais je ne peux pas amener le lave -vaisselle… Si vous avez déjà eu des situations similaires comment est-ce que je pourrais faire? Merci.

Bien cordialement,

Alice


# Lave vaisselle

Commentaire de Jacques lors d'un échange à distance : Vérifier que l'eau arrive bien Hum! Pour l'arrivée d'eau, certains lave-vaisselles ont un système anti fuite ou débordement sur le tuyau d'arrivée d'eau. Regarder  si le problème ne viendrait pas de là ? quel code défaut est affiché, si l'ordre d'ouverture fermeture de l'électrovanne arrive bien . Vérifier que l'électrovanne fonctionne ou pas [...]

Le "lave vaisselle ne chauffe plus" est une panne fréquente. Une résistance sert pour le chauffage ( de l'ordre de 50 ohms ). Le remplacement de la pièce a été réalisé avec succès

<img width="535" height="757" alt="image" src="https://github.com/user-attachments/assets/eaed8f2a-2c7e-43cc-b921-2f13ac026b25" />

Pour démonter et surtout remonter les tuyaux de la résistance chauffante il faut une pince coudée spéciale. En général il y a peu de place pour y accéder et j'ai pris un serre joint.

<img width="460" height="416" alt="image" src="https://github.com/user-attachments/assets/ad5c7525-fe7e-4725-80a2-a5a1cc85d907" />

Le modèle vendu en pièce détaché est souvent fourni avec un  serre joint à vis

<img width="150" height="218" alt="image" src="https://github.com/user-attachments/assets/c9adc20d-2f0c-48bc-a6df-913f8ff55166" />

# fuite de la cuve

### Fuite de la cuve

le diagnostic de la panne a été fait à distance par échange de message ; j'ai retracé ci après la réparation : la panne a été trouvée avec une fuite de la cuve !

![image](https://github.com/arnaudrco/exemples/assets/90700891/c87b9023-d259-46b2-aa3e-3dfe9847ad2e)

chronologie et essais :

Il y a quelques jours, en plein lavage, le lave-vaisselle fait ce petit bruit de pompe continuel et ne finit pas son programme. On ouvre, la vaisselle est à peu près propre et le lave-vaisselle est vide d'eau, la vaisselle n'est pas tout à fait sèche.
On vide le lave-vaisselle, on essaie de le faire tourner à vide : il ne démarre pas le cycle de lavage.

Après quelques jours de vaisselle à la main, on profite du jour férié pour tenter autre chose !
- nettoyage du filtre d'arrivée d'eau, et on lance le lave-vaisselle en "prélavage" : le cycle ce fait normalement. Youpi ! On essaie de le faire tourner à vide : le cycle démarre, vidange initiale, admission d'eau, tourne normalement un moment, puis fait un petit bruit de pompe continuel et ne finit pas son programme. On ouvre, le lave-vaisselle est vide d'eau mais pas sec, le réservoir à lessive a été ouvert au cours du cycle.
- on lance un "prélavage" : pas d'admission d'eau... 
- on suit le mode d'emploi en cas de témoin "entrée/vidange" allumé : extraction et nettoyage du filtre d'arrivée d'eau, du clapet anti-retour de l'eau de vidange et on vérifie qu'il n'y a rien qui gène la rotation de la pompe de vidange.
- on sort le lave-vaisselle de son logement pour vérifier que les durites ne sont pas tordues.
- lave-vaisselle sorti et durite de vidange dans un seau : on met un peu d'eau dans le lave-vaisselle et on lance un "prélavage" : début de cycle semble normal, puis petit bruit de pompe continuel et ne finit pas son programme. On ouvre. Atmosphère chaude et humide, il y a eu de l'eau dans le lave-vaisselle. Le niveau d'eau au niveau de la pompe de vidange est au plus bas. Il y a de l'eau dans le seau.

Donc : admission d'eau un peu aléatoire. Vidange qui semble normale. Bruit de pompe qui ne s'arrête pas. Fin de cycle, en particulier séchage qui ne commence jamais. (il n'y a pas de séchage en mode prélavage, mais le cycle ne s'arrête pas). 

Programmateur encrassé qui n'arrive pas à passer à l'étape "fin de programme" ?
Pb de séchage en plus ? (ça, ça ne serait pas étonnant, ça fait un moment que le lave-vaisselle fait des glouglous au moment du séchage). Si c'est un pb de programmateur, comment ça se répare ?


Nouvel élément aujourd'hui : il y a manifestement de l'eau qui arrive dans le fond de la carcasse du lave-vaisselle (où elle ne devrait pas être : fuite intérieure...). Quand on vide cette eau en inclinant le lave-vaisselle vers le fond, ça démarre bien à tous les coups. Hypothèse : un capteur de fuite dans le  fond de la carcasse qui impose de vidanger, et qui fait vidanger tant qu'il y a de l'eau. Donc, demain après-midi après le Repair Café, démontage du fond du lave-vaisselle pour vérifier d'où peut venir toute cette eau ! Je ne manquerai pas, en plus, de vérifier si il n'y a pas un pb de pressostat à déboucher, au grand âge atteint par le lave-vaisselle, ce ne serait pas étonnant...

Le lave-vaisselle a l'air impeccable, pas une trace de calcaire à l'intérieur (sauf dans le fond de cuve et au niveau du flotteur qui fait contact quand il y a de l'eau). Une excellent candidat à la fuite : le joint de bas de porte, fendu... il n'y a plus qu'à trouver un remplaçant !
Je vais faire de la pub pour mon lave-vaisselle : après 15 ans de bons et loyaux services quotidiens, il réclame juste un nouveau joint de bas de porte pour repartir :-) par contre le joint de porte a l'air spécifique à la marque, et il a dû changer de forme pour les derniers nés, il ne va pas être complètement évident à trouver.

### débitmètre à nettoyer

![image](https://user-images.githubusercontent.com/90700891/226207181-30329919-b71c-480e-8183-fe75a0c21595.png)

Réalisée à l'aide de Thierry de Verrière le Buisson

- Du jour au lendemain, sans signe annonciateur, notre lave-vaisselle s'est mis à provoquer des coups de bélier, répétitifs, dans les canalisations d'eau et il n'atteint plus la phase de lavage (pastille non libérée).

- L'échange du débitmètre a permis de remédier à la panne du lave vaisselle (remplissage /vidange en continu sans lancement du programme).

- Le lave-vaisselle ne démarrait pas vraiment, bouclant sans fin sur <remplissage puis vidange partiel>. Après avoir cherché sur Internet, j'ai vu que la panne était probablement due à ce débimètre : le lave-vaisselle se remplit, mais ne détecte pas ce remplissage, jusqu'à ce que la sécurité de trop plein le fasse se vider (mais pas stopper le remplissage) donc ça boucle sans fin. Une fois remplacé le débimètre, tout est rentré dans l'ordre.

Après démontage, nettoyage des tuyaux et remontage, le lave-vaisselle de Thierry est reparti !

https://www.repaircafe-orsay.org/des-reparations-faciles-et-rapides/

Pages connexes :

* [ Réparer-un-micro-onde](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde)
* [ Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [ Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [ Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [ Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [ Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)

