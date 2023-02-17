
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [réseau MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
* [Réalisations Énergie renouvelable](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)


https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT


# Capteur esp Tasmato

## avec un module esp32

Amusez à lire votre consommation avec votre linky et un module du commerce esp32 

![image](https://user-images.githubusercontent.com/90700891/216813110-4615a096-0d86-45c9-92c9-67f2f46b4efe.png)

## avec un module SONOFF

Amusez à lire votre consommation avec votre linky et un module du commerce SONOFF 

![image](https://user-images.githubusercontent.com/90700891/215044942-4b8e03d3-2f58-4474-a95a-4820cf906d65.png)

Voici l'intérieur du module

![image](https://user-images.githubusercontent.com/90700891/215045350-ca409f03-37be-4db5-bcec-be39858ebada.png)

Et le coté soudure

![image](https://user-images.githubusercontent.com/90700891/215044754-e9d6d04d-20f2-4f3c-9250-26dc78b0bdd8.png)

J'ai programmé le module avec la version Tasmota comprenant la téléinformation https://jason2866.github.io/Tasmota-specials/ ou en suivant les instructions https://www.tutos.eu/6215

Voici mon "programmeur" et une version avec MOSFET d'un opto-coupleur 

![image](https://user-images.githubusercontent.com/90700891/215045835-5e27ec51-ff92-49f7-af5a-34d38a42ca27.png)

SONOFF avec TASMOTA est très pratique pour gérer des programmateurs pour le chauffe eau ou les radiateurs

![image](https://user-images.githubusercontent.com/90700891/215708653-805bff54-63f1-4261-ad7d-93de5f65df1f.png)

SONOFF est à l'intérieur de la boite de fusible 

![image](https://user-images.githubusercontent.com/90700891/215817420-1849cb23-dff4-45a4-8059-64c8cc3e4f2b.png)


Amusez vous à lire votre consommation avec votre linky, un opto-coupleur PC817 et un simple esp32 : nous relions les fils (blanc et rouge) L1 L2 venant du compteur Linky à gauche, l'entrée pin 23 de l'esp32 décode le signal 

![tele](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-tele.png)

Nous pouvons relever notre comsommation LINKY avec un simple esp relié au compteur Linky avec un opto-coupleur PC814 ! Pour aller plus loins consulter le [github](https://github.com/hallard/WeMos-TIC)

![tasmota](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/tasmota.png)

Amusez vous à télécharger le logiciel Tasmota sur un esp en appuyant sur la touche "connect" ! Il faut un navigateur compatible avec "web browser" comme chromium. Brancher un esp sur prise USB et en même temps naviguer sur l'adresse https://jason2866.github.io/Tasmota-specials/

![install](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/install.png)

Déclarer sur la page configuration l'entrée Téléinfo Rx sur la pin GPIO13 (ou D7) pour un esp 8266 ou GPIO23 pour un esp32

![conf](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/conf.png)

Il reste à brancher le fil de téléinformation de votre compteur en utilisant LINKY 

# Capteur LINKY

Nous avons 2 fils L1 et L2 disponibles sur le bornier LINKY

![bornier](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/bornier.png)

Le schéma électrique du bornier avec les 2 fils L1 et L2 de sortie

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/TIC.png)

Nous isolons par un opto-coupleur la sortie L1 L2 venant du compteur  

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/opto817.png)

la résistance est optionnelle si vous utilisez le mode PULLUP des entrées esp ; avec une diode LED nous avons un opto-coupleur très simple qui allume la LED en présence du signal L1 L2

![image](https://user-images.githubusercontent.com/90700891/217182671-38679142-15ae-42a1-b27f-a4fae8b25ef2.png)

Le montage décrit dans le site https://miniprojets.net/index.php/2019/06/28/recuperer-les-donnees-de-son-compteur-linky/ utilise un PC814 et 2 résistances

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-814.png)

Il est aussi possible d'utiliser les connecteurs C1 C2 pour remonter l'information si vous n'avez pas l'option heure creuse

![C1C2](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/C1C2.png)

Nous avons maintenant l'information de notre consommation. Nous pouvons aller plus loin en suivant notre consommation avec un serveur : enedis pour le compteur linky ou notre propre serveur avec Home Assistant ou Domoticz





