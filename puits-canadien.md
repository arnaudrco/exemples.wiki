Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

# ventilation d'un puits canadien

Question de Philippe : Comment contrôler un ventilateur en fonction de la température et/ou de l'hygrométrie ? L'idée est d'utiliser un puits canadien sous-dimensionné au mieux : le dispositif couperait en intersaison selon des seuils haut et bas de température et d'hygrométrie. J'ai la possibilité de commencer avec un Raspberry mais je cherche une solution plus légère avec un ESP32? ou plus intégrée comme une solution à base de modules Shelly. 

<img width="677" height="421" alt="image" src="https://github.com/user-attachments/assets/9b141cfe-a4cb-46e0-abad-5270c71c4a4a" />

Pour commander à distance le ventilateur d'un puits canadien, il est recommandé d'installer un système automatique piloté par un thermostat extérieur, permettant de réguler l'entrée d'air et d'optimiser le rafraîchissement selon les conditions climatiques

* Marche/arrêt à distance : un relais connecté commande l’alimentation du ventilateur depuis une application ou une interface domotique.
* Réglage de la vitesse : possible seulement si le moteur le permet. Un variateur ordinaire n’est pas compatible avec tous les ventilateurs ; il faut vérifier le type de moteur et les indications du fabricant.
* Commande automatique : des sondes de température, et éventuellement d’humidité ou de CO₂, déclenchent ou arrêtent la ventilation selon des seuils définis.
* Commande manuelle à distance : elle peut compléter l’automatisme, par exemple avec les modes « Auto », « Marche forcée » et « Arrêt ».

Source https://www.reno-info-maison.com/puits-canadien-interet-et-prix-_r_32_a_713.html

## fonctionnement été/hiver

<img width="386" height="268" alt="image" src="https://github.com/user-attachments/assets/a6601de1-21c9-4fe1-9ef2-ff81606badfb" />

En été, le sol étant plus frais que l’air extérieur, et le puits permet de rafraîchir le logement. Tandis qu’en hiver, l’air contenu dans les tuyaux (enterrés dans le sol) est plus chaud que l’air ambiant, ce qui contribue à réchauffer l’habitation. En effet, la température du sol à une profondeur de 2 m est d’environ 15° en été et 5° en hiver (mais elle peut varier considérablement en fonction du climat)

<img width="456" height="324" alt="image" src="https://github.com/user-attachments/assets/99cf0a8e-7cbb-4294-8d50-84dd8106bd69" />

source https://www.toutvert.fr/puits-canadien

# Paramétrage

avec tasmota ou esp easy , pour relever température et hygrométrie  et actionner un ventilateur  

## allumer une ampoule

Test avec simple ampoule 🙂 La deuxième étape est de rajouter une sonde de température supplémentaire sur le SonOff

## avec espeasy

<img width="1600" height="222" alt="image" src="https://github.com/user-attachments/assets/39f06703-6a83-4b15-a7bd-1f3c3638cf60" />

Un capteur s'ajoute dans le menu "device"

<img width="608" height="593" alt="image" src="https://github.com/user-attachments/assets/60678461-d898-4c0f-a32a-acf5126a58af" />


# Liens

* [MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)