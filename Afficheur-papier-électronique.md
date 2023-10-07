8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Les afficheurs papier électronique sont longtemps restés mystérieux à programmer ; avec un esp j'ai préparé un programme de test ; ils ont l'avantage de ne rien consommer au repos 

https://github.com/arnaudrco/exemples/assets/90700891/c82204a0-a50d-4996-9472-2cd90e2aa461

La communication avec l'afficheur est "cablée" par le module esp. Deux broches sont toujours les mêmes 
* Clock D5
* SDA D7

Pour avoir les brochages sur esp , j'ai pris modèle sur [électronique-de-voiture](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture) 

![image](https://github.com/arnaudrco/exemples/assets/90700891/cd97a7e0-8f6d-4109-9d3e-5ac0cdcc5012)

Je peux modifier dans le programme 4 fils 
* CS D3
* DC D1 
* RST D4
* BUSY D0

code disponible [ici](https://github.com/arnaudrco/exemples/tree/main/Epaper_ESP8266)

![image](https://github.com/arnaudrco/exemples/assets/90700891/19628b69-4c63-46c2-b998-d9d5322a3761)

Difficile à inventer ; en cherchant à partir des données constructeurs j'ai trouvé pour ce composant 2.13 pouces, 3 couleurs, compatible esp ; pour le composant testé, le nom a rentrer est avec l'en tête GxEPD2_3C et le processeur graphique SSD1680

    GxEPD2_3C<GxEPD2_213_Z98c, GxEPD2_213_Z98c::HEIGHT> display(GxEPD2_213_Z98c(/*CS=5*/ D3, /*DC=*/ D1, /*RST=*/ D4, /*BUSY=*/ D0)); // GDEY0213Z98 122x250, SSD1680


je regrette que les constructeurs ne donnent pas directement le nom utilisé dans le dépôt GitHub ; la difficulté est de trouver le nom du bon afficheur dans la bibliothèque  ; GxEPD2 ( avec la dernière mise à jour ) est une très bonne bibliothèque, particulièrement efficace et riche en modèles 

1. [Afficheurs-autonomes](https://github.com/anumby-source/developpement-voiture/wiki/Afficheurs-autonomes)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous)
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