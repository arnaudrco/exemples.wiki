8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

La lampe torche est difficile à réparer ; les vieilles batteries ne se trouvent plus et les diodes LED sont en court-circuit. Heureusement, nous avons des outils. Avec une plaque spéciale pour dessouder, Thierry a pu retirer les LEDs défectueuses pour les remplacer. Après le circuit de recharge sera à adapter pour une batterie de recyclage. Zéro plastique jeté !

<img width="246" height="247" alt="image" src="https://github.com/user-attachments/assets/b0daefc3-0c4c-4ce9-813d-5768fd4a58db" />

# Les étapes de la réparation

La réparation n'est pas finie ; avec Thierry nous prenons des photos en cours de réparation ; ici le montage des LEDs

<img width="379" height="347" alt="image" src="https://github.com/user-attachments/assets/d04801ac-fba7-4be7-af6a-62bed3f1bce1" />


lampe torche ouverte

<img width="709" height="640" alt="image" src="https://github.com/user-attachments/assets/ce7842db-a7f6-4fcd-a74c-4e19ac261580" />

Thierry a commencé un schéma du LUMITORCHE avec 12+6 LEDs don 12 en périphérie et certaines en court circuit.

<img width="514" height="454" alt="image" src="https://github.com/user-attachments/assets/bca2ab99-e70c-4f0f-81cc-a9d117167486" />

Nous pouvons mettre 6 LEDs plus puissantes au centre ; les batteries cylindriques sont de la récup PC : elles sont dejà soudées ensemble et donne une batterie de 4 A heure!

# messages 

Une lampe torche ne fonctionnait plus depuis longtemps ; Thierry ne veut pas jeter et elle servait pour aller à la cave ; c'est parti : Thierry essaye une alimentation réglable pour tester une LED !
 
<img width="230" height="289" alt="image" src="https://github.com/user-attachments/assets/5790e284-fc6e-4aa9-a9c7-61105e5a7fda" />

"Bonjour
Je passerai samedi prochain avec l'engin.
Ce qui m'intéresse, si possible, C'est que la lampe fonctionne pour que je puisse à l'occasion éclairer ma cave non électrifiée.
Si on peut trouver une solution "moderne" et durable pour la réparer, je suis partant.
Je n'exige pas une restauration à l'identique de l'objet.
Les dimensions des batteries sont 65x44x35 (mm)
Je suppose que le casier est un poil plus grand
44 pour 2 batteries de 22 accolées
65mm est la longueur
Il faudra trouver un moyen de caler une (ou des) batterie cylindrique dans un casier rectangulaire.
Bonne semaine et à samedi."

Réponse : "la première étape va être de vérifier les LEDs en court-circuit pour avoir un éclairage ; j'ai une série de LEDs blanches, joli travail de soudure en perspective Thierry ; pour le casier, les éléments Lithium 18650 font 65x18 donc rentrent si on les soudent "

"Au moins, on a une chance de s'amuser un peu.
Pour le casier à batterie, 
je pensais que l'on pourrait découper un petit bloc de polystyrène avec un cutter,
 je ne sais si c'st une bonne idée.
À samedi"

# Matériel nécessaire

<img width="756" height="669" alt="image" src="https://github.com/user-attachments/assets/86dabea8-c2e7-469f-ac8b-d3f594e7a14b" />

l'anode (+) se voit par transparence , il y a une sorte de coupelle sur la cathode (-)

<img width="116" height="175" alt="image" src="https://github.com/user-attachments/assets/c719ca11-5e42-499a-9253-ecab059c7f2c" />


matériel pour la lampe : une batterie "18650" et un module adaptateur de tension pour les LEDs

<img width="241" height="274" alt="image" src="https://github.com/user-attachments/assets/389841e7-ee3d-4309-85fb-b13d1cd12a9d" />

# avoir un éclairage LED puissant

pour le cercle central : j'ai des LEDs avec une lentille de focalisation intégrée : pas mal ?

<img width="736" height="645" alt="image" src="https://github.com/user-attachments/assets/8471a27c-74b8-47a1-beef-2d813090e5b3" />


https://www.repaircafe-orsay.org/reparer-pour-donner/

# chargeur

Le système de charge d'origine de Thierry utilise une simple capacité et un redresseur par diode ; à vide la tension est de plus de 300 V ; il faut un limiteur de tension  (tl431)


<img width="492" height="180" alt="image" src="https://github.com/user-attachments/assets/8cb04a83-91fc-4e1e-b404-7ac7f156987f" />

## régulateur 2.5 V

C'est un circuit magique ; il dissipe 0.3 W ; il peut se régler sur toutes les tensions ! si nous le branchons sur une résitance en court circuitant la porte d'entrée (référence de tension) , c'est une régulateur 2.5 V

<img width="521" height="416" alt="image" src="https://github.com/user-attachments/assets/969c5413-d786-4801-b1a6-2d7bc9e6918b" />

## régulateur 4.2 V

si nous voulons avoir d'autres tensions avec un pont de résistances 

<img width="643" height="362" alt="image" src="https://github.com/user-attachments/assets/982e37d8-5a3c-49c7-a5f0-36fc787bd0f0" />

brochage

<img width="449" height="194" alt="image" src="https://github.com/user-attachments/assets/66994c9c-1706-47b9-ac5a-8662eb692fd2" />

Une Zener programmable en tension ; voici un limiteur de tension ajustable (tl431) avec R1 = 33 K et R2 = 56 K Ohms.

<img width="509" height="487" alt="image" src="https://github.com/user-attachments/assets/3ecb8188-d672-4989-a142-d8a52b474162" />

## chargeur isolé

<img width="235" height="237" alt="image" src="https://github.com/user-attachments/assets/b55a2820-649e-4a92-be2e-7e04c97b4fa5" />

j'ai des petits chargeurs pour Lithium : ce sera plus simple et mieux isolé du 220 V 

* [alimentation](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck#modifier-le-voltage-dune-alimentation) 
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


Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)
