8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Fred de Bures est effrayé par le nombre de lampes de jardin jetées ; elle se recharge mais leur durée de vie est trop courte ; une simple guirlande et une batterie recyclée suffisent

Le chemin était très sombre la nuit ; avec une guirlande et une vieille batterie de 12V reliée à un mini panneau solaire : quelle allée prestigieuse !

<img width="586" height="399" alt="image" src="https://github.com/user-attachments/assets/07313c60-cd6b-4913-b695-ca5ff49e5b2e" />

# Batterie pour éclairer un chemin de nuit

Un [interrupteur solaire](https://github.com/arnaudrco/exemples/wiki/Interrupteur-et-variateur) éteint l'éclairage de jour. 

<img width="368" height="343" alt="image" src="https://github.com/user-attachments/assets/8b2e50a1-8b60-4869-b00b-f72623097f47" />

Un panneau solaire recharge la batterie de jour ; un module (ici un MT3608)  transforme en 28 V la tension de la batterie pour allumer une guirlande lumineuse placée  tout le long du chemin 

<img width="295" height="220" alt="image" src="https://github.com/user-attachments/assets/2b24f4a5-34e7-4e89-b0b0-1e7c04f28d25" />



le boîtier est ouvert. 
<img width="920" height="682" alt="image" src="https://github.com/user-attachments/assets/a5f0f6a5-646a-43a0-91e7-87bd4f3ea5de" />

## montage électrique

<img width="1172" height="676" alt="image" src="https://github.com/user-attachments/assets/4c1694b1-377e-4a5c-b7a2-e728fd2e8b32" />


# Onduleur 22 V

Les [batteries](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie) de certains appareils ont 6 éléments 3,7 V soit 22,2 V (6S) 

## alimentation 220 V

<img width="1200" height="602" alt="image" src="https://github.com/user-attachments/assets/eecf4097-4a8d-4b6f-89c3-8334d7e68205" />

## connecteur fort courant XT90

<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/1987b714-42cd-4f9b-bd82-626909f3abbf" />

## réglage onduleur

<img width="584" height="342" alt="image" src="https://github.com/user-attachments/assets/4e969021-944e-4959-9095-336f8c430216" />

# Power Bank toutes tensions

Les Power Bank ne fournissent qu'une seule tension de 5V sur USB ; les batteries de stockage utilisent très souvent des montages en séries d'éléments standards type 18650 ; un seul élément en panne et l'ensemble est en panne ; un simple convertisseur fait l'affaire pour avoir une tension réglable

il existe des produits commerciaux

<img width="259" height="232" alt="image" src="https://github.com/user-attachments/assets/1c250bb0-d2f9-423f-a66d-c40bf8f35804" />

J'ai monté le mien avec  un Booster MT3608, Module élévateur DC-DC réglable 2A Max 2V-24V à 5V 9V 12V 28V

<img width="385" height="195" alt="image" src="https://github.com/user-attachments/assets/a348ae78-50a6-4881-baf5-8e64f2121077" />

je peux aussi descendre la tension  avec un convertisseur de tension XL4005 (Box DC-DC stepdown)

<img width="400" height="480" alt="image" src="https://github.com/user-attachments/assets/2f2c589f-1706-4909-8d49-109ab33d8433" />

sur [thingiverse](https://www.thingiverse.com/thing:3235331)

Réalisé dans [Générateurs-et-mesures](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)

impression 3D [ici](https://github.com/arnaudrco/exemples/wiki/Impression-3D)


# Stockage amovible

José a réalisé un stockage d'énergie amovible pour transporter une batterie, un onduleur pour alimenter un jardin partagé avec une poubelle recyclée

![image](https://github.com/arnaudrco/exemples/assets/90700891/86a4d57b-9216-4142-8b51-76dfb9e3ebd8)


Vue de dessus

![image](https://github.com/arnaudrco/exemples/assets/90700891/2fe4935b-78ef-4b31-a384-41401ed6ca84)


Vue du kit ouvert

![image](https://github.com/arnaudrco/exemples/assets/90700891/698fe9a5-fca5-423b-9c17-4c2ecbad300c)


# Réaliser un système de stockage d'énergie avec de la récupération

Les batteries sont des anciennes batteries de PC portables

Le stockage est compliqué ; Fred de Bures à réalisé son propre prototype ; il a récupéré un ancien bloc autonome d'éclairage de sécurité (BAES) d'un immeuble 

![image](https://github.com/arnaudrco/exemples/assets/90700891/0c8a30b9-887e-4653-bdc2-35a4e2222b9b)

Partie batterie protégée dans le bac

![image](https://github.com/arnaudrco/exemples/assets/90700891/55f755d3-06df-486a-a3ff-56abbd405ed6)

Batterie terminée, 500 Wh qui peut monter à 650wh. Bien solide avec des rails métalliques en bas et son bac plastique construit à partir du reste du BAES ; voici le montage 

![image](https://github.com/arnaudrco/exemples/assets/90700891/88a43d88-0cc5-4583-a726-6582b429e870)

# stockage d'énergie version commerciale

https://www.lemoult-e.fr/

![image](https://github.com/arnaudrco/exemples/assets/90700891/37ba894a-0c75-47df-9c43-00ff0cb50c88)


Commentaire de Fred : une batterie de 14 kWh me paraît intéressante : en prenant un tarif tempo vous divisez par deux vos factures car les batteries ne seront chargées que la nuit au tarif de 50 %. 

![image](https://github.com/arnaudrco/exemples/assets/90700891/c4cf1a93-ec3f-42c8-b6ff-63b8d22c7a11)

# sans stockage d'énergie électrique

J'utilise mon balon d'eau chaude en le chauffant avec [Plusieurs-panneaux-solaires](https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


pour aller plus loin lire l'article https://www.anumby.org/vous-avez-dit-low-tech/ ou https://www.anumby.org/mix-energetique-a-lanumby/

* [batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [interrupteur](https://github.com/arnaudrco/exemples/wiki/Interrupteur-et-variateur)
* [batterie-de-vélo-électrique](https://github.com/arnaudrco/exemples/wiki/V%C3%A9lo#batterie-de-v%C3%A9lo-%C3%A9lectrique)
* [Réalisations à Bures](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations à Orsay](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204) et le wiki lowtech en préparation [ici](https://github.com/arnaudrco/visio/wiki/Low-Tech)
