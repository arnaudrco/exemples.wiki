Mieux connaître sa consommation électrique donne l’occasion de savoir comment faire des économies d'énergie!

![home-energie](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/home-energie.png)

https://github.com/arnaudrco/exemples/tree/main/connaitre-sa-consommation

# Capteur OWL

Le site  [cachem](https://www.cachem.fr/domoticz-owl-cm-180-consommation-electrique-temps-reel/) et [anumby](https://www.anumby.org/projet-compteur-de-consommation-electrique-portable/) donnent des photos et des explications  

![kit](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/kit-owl.png)

Nous allons regarder comment monter le capteur du kit de montage 

## Montage OWL au niveau du tableau électrique

nous avons installé le capteur sur le fil marron du tableau électrique en prenant bien soin de couper le courant 

![home-disjoncteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/instal-compteur.png)

## Montage OWL au niveau du disjoncteur

nous avons installé le capteur sur le fil noir du tableau électrique en prenant bien soin de couper le courant 

![home-disjoncteur](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/install-disjoncteur.png)

# Capteur LINKY

Nous avons 2 fils L1 et L2 disponibles sur le bornier LINKY

![bornier](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/bornier.png)

Le schéma électrique du bornier avec les 2 fils L1 et L2 de sortie

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/TIC.png)

Nous isolons par un opto-coupleur la sortie L1 L2 venant du compteur  

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/opto817.png)

Le montage décrit dans le site https://miniprojets.net/index.php/2019/06/28/recuperer-les-donnees-de-son-compteur-linky/

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/opto.png)

Il est aussi possible d'utiliser les connecteurs C1 C2 pour remonter l'information si vous n'avez pas l'option heure creuse

![C1C2](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/C1C2.png)

Nous avons maintenant l'information de notre consommation. Nous pouvons aller plus loin en suivant notre consommation avec un serveur : enedis pour le compteur linky ou notre propre serveur avec Home Assistant ou Domoticz

# Serveur Home Assistant

Le serveur a été installé sur un raspberry pi 4 avec 2 Go de RAM en suivant [installation](https://www.home-assistant.io/installation/raspberrypi) . Si vous voulez vous amuser à l'utiliser en mode ligne en connectant un écran sur la prise micro HDMI du pi le login est "root" sans mot de passe  

![pi4](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/pi4.png)

Une autre version  raspberry pi 4 avec les cartes amovibles "cm4" est possible avec seulement 1Go de mémoire. Ce module pi4 est très sobre en énergie et utilise environ 2 Watts. En prenant une version eMMC vous n'avez même pas besoin de prendre une carte SD et le démarrage est foudroyant !

![cm4](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/cm4.png)

l'installation est automatique en prenant la carte SD toute préparée ; l'installation en ligne de commande avec raspbian-config ou orangepi-config est possible mais fastidieuse


![home-energie](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/hass.png)

# Serveur Domoticz

Le serveur a été installé sur un orange pi avec 512 Mo de RAM en suivant [installation](https://www.sigmdel.ca/michel/ha/opi/domopiz_01_fr.html#Domoticz_Settings) .

![orange](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/orange.png)

L'installation avec une seule ligne de commande "curl -sSL install.domoticz.com | sudo bash" est automatisée et décrite par https://www.sigmdel.ca/michel/ha/opi/domopiz_01_fr.html#Install_Domoticz

Maintenant, vous pouvez vous amuser à réaliser un boîtier en 3D ou un socle en bois

![pione](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/pione.png)

## lecture de la consommation électrique

la consommation électrique est détaillée

![consommation](https://github.com/arnaudrco/exemples/blob/main/consommation.png)

## onglet sur les capteurs reliés au serveur 

![mesure](https://github.com/arnaudrco/exemples/blob/main/mesure.png)

## affichage de la meteo

![meteo](https://github.com/arnaudrco/exemples/blob/main/meteo.png)

Merci à Frédéric et Julio d'Anumby pour leur aide et les copies d'écran
