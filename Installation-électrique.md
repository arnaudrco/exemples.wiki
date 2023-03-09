8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

* [PWM-et-MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Réalisations Énergie renouvelable](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
* [Convertisseur de tension](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
***

# Réparer une installation ancienne

Comment réparer une installation ancienne ? Page en cours de construction

## connecteurs automatiques

Installation électrique à refaire. Je ne connaissais pas les connecteurs automatiques. Pratiques : le menuisier avait refait le meuble ; les prises ne marchaient plus dans toutes les chambres de l'étage ; l'ancienne installation reprenait les fils à partir ... de l'interrupteur. Les fils sont maintenant regroupés sur des connecteurs automatiques

![image](https://user-images.githubusercontent.com/90700891/221419365-047f0429-5a44-4fb3-976b-3a07162ea06e.png)


utilisation de connecteurs automatiques 

![image](https://user-images.githubusercontent.com/90700891/221419200-f86b3db1-ccbc-4593-b472-cf21a9919f34.png)

# Guides

voir le guide Legrand assez bien fait pour savoir un peu ce qu’il faut faire. [ici](https://github.com/arnaudrco/exemples/blob/main/infographie-norme-nfc15100-grand-public.pdf)

Après on peut les aider facilement à savoir ce qui est important ou pas et les écarts qu’on peut s’autoriser, en fonction de leur installation.

je dirais qu’il faut commencer par remplacer le tableau s'il est ancien, en espérant que les fils soit OK et qu’il y ait une terre.

venir voir l'installation et donner au moins un conseil, une liste des choses à faire ou a acheter…

# Normes de sécurité pour installation électrique


![image](https://user-images.githubusercontent.com/90700891/221413209-59c4e65a-aaea-42c8-b8b5-fc22f875e603.png)


https://fr.electrical-installation.org/frwiki/Caract%C3%A9ristiques_des_sch%C3%A9mas_TT,_TN_et_IT

# table isolée électriquement

Pour tester des appareils susceptibles d'avoir une fuite de courant vers la terre, nous prenons uniquement dans la table isolée électriquement les 2 fils L et N et une simulation de prise de terre pour couper le courant sur la table en cas de fuite. Le disjoncteur différentiel du secteur en amont de la prise de courant à gauche n'est pas perturbé.

![image](https://user-images.githubusercontent.com/90700891/222676962-d774a2c8-ddde-45b0-af6c-00f5af3b7d17.png)

# risques d'électrisation

les fiches du repair café paris [ici](https://academie.repaircafeparis.fr/index.php/comprendre/les-risques/171-rce-02-le-risque-d-electrisation-par-un-outil-de-test)

![image](https://user-images.githubusercontent.com/90700891/222916467-e6673f36-dff2-4618-ab20-cb108208b91a.png)

# Condensateurs de filtrage

Ces condensateurs sont identifiés comme étant soit de classe X (placé entre phase et neutre), soit de classe Y (placé entre phase et terre), et suivi d'un chiffre qui indique la tension maximum impulsionnelle :
- X1 supporte une pointe de 4 kV max
- Y1 supporte une pointe de 8 kV max
- X2 supporte une pointe de 2,5 kV max (généralement ce sont ceux qui équipent nos machines)
- Y2 supporte une pointe de 5 kV max
Ils ont aussi une tension de service, généralement 250 ou 275V. Autant choisir la tension la plus élevée si elle est disponible.

Donc en cas de remplacement, il est essentiel de remplacer ces condensateurs par un composant de même classe X ou Y selon sa position.

Cf les recommandations du site pour les condensateurs de filtrage https://forum.system-cfg.com/viewtopic.php?t=8499


Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)