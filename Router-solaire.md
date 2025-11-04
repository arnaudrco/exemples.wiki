8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Cette page ne présente pas d'originalité ; les montages ont été fait en suivant les tutos donnés en référence mais je propose de commencer par une version arduino avec une boucle de courant (ref 2) et une réalisation de mesure pour regarder travailler le Linky avec [Relever-sa-comsommation-LINKY-avec-un-simple-esp](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp) 

Les panneaux solaires ou les éoliennes produisent souvent plus que je consomme en énergie ; j'ai commencé à construire un power router en suivant les conseils de Fred et de l'association P'titWatt avec l'[utilisation-dune-sonde-de-courant-et-de-tension](https://github.com/arnaudrco/exemples/wiki/Router-solaire#utilisation-dune-sonde-de-courant-et-de-tension-simple-uxi) ; avec le site d'André Buhart, il y a encore plus simple : le LINKY fournit directement les informations de l'injection 

https://www.anumby.org/pv-routeur/

Prototype de routeur monté avec un arduino 

<img width="300" height="169" alt="image" src="https://github.com/user-attachments/assets/d51180eb-774f-4413-b8a7-6f8c5cd5c9c8" />


![image](https://github.com/arnaudrco/exemples/assets/90700891/6878ecd7-0ec7-49bb-8e65-26b188cc9bab)


# Utilisation de LINKY

Le Linky n'est pas très simple  : je propose des modifications mineures pour avoir un fonctionnement pour passer la vitesse de 9600 (mode "standard") à 1200 bauds sur le Linky en mode "historique" , supprimer le debug à distance, simplification de l'opto-coupleur réduit à 2 composants en mode 1200 bauds : cela marche mais j'ai commencé par une pince ampèremétrique sur le compteur avant d'utiliser le Linky

"Le Linky donne toute les 2s, la puissance instantanée apparente soutirée SINSTS, la puissance instantanée apparente injectée SINSTI, mais ce qui nous intéresse le plus, c’est la puissance active en W qui n’est pas fournie. Néanmoins, en analysant l’énergie en Wh, EAST et EAIT, on a une mesure de la puissance active moyenne sur une longue période.

Avec SINSTS et SINSTI, on voit immédiatement si on consomme ou injecte de la puissance, ce qui est le plus important pour le routeur même si on ne connait pas la puissance active avec exactitude. Il y a également un paradoxe avec SINSTS et SINSTI, car une puissance apparente est le produit de la tension efficace par le courant efficace qui ne tient pas compte de la phase ou du sens de transfert (soutiré ou injecté). Cette distinction faite par le Linky nous sera utile.

Par la suite, pour le pilotage des actions, on utilise la variable Pw qui correspond à la Puissance Active Moyenne Soutirée – Puissance Active Moyenne Injectée.
Pw > 0 on soutire de l’énergie en provenance d'Enedis
Pw < 0 on injecte de l’énergie vers le réseau public Enedis"

Nous connectons PIN 26 le LINKY

![image](https://github.com/arnaudrco/exemples/assets/90700891/639fd6b4-43e8-4f53-811d-f639692b6b06)

Une fois connecté, les informations brutes sont affichées 

![image](https://github.com/arnaudrco/exemples/assets/90700891/1028e887-014d-47b7-b272-4299aef81e5e)


## Test 

avec une sonde ampèremétrique, tension et courant sont affichés 

![image](https://github.com/arnaudrco/exemples/assets/90700891/6e9de0a3-9e11-43c1-8c9c-71dfc20022e9)

" Sur certaines configurations, lors de la compilation, il y a une erreur de librairie inexistante :…..include <hwcrypto/sha.h>
Avec un editeur de texte, ouvrez le fichier dans vos bibliothèques Arduino C:\Users\Utilisateur\Documents\Arduino\libraries\RemoteDebug\src\utility\Websockets.cpp. Le début de l’adresse peut changer suivant l’utilisateur. Retrouvez le dossier Arduino pour localiser le fichier dans les sous-dossiers. A la ligne 42, remplacez : #include <hwcrypto/sha.h> par #include <esp32/sha.h> "

J'ai supprimé le mode RemoteDebug dans le code pour éviter l'erreur qui est mentionnée par l'auteur ; le paramétrage est très agréable ; le router est vu sur le reseau ici 192.168.1.5

![image](https://github.com/arnaudrco/exemples/assets/90700891/498094de-6191-496a-8966-b5a33759555b)

Pour avoir les informations par MQTT, je rentre mon adresse 192.168.1.90 dans le menu très clair

![image](https://github.com/arnaudrco/exemples/assets/90700891/69af39c7-c5ff-4ea1-a670-3c78bbf6c7bb)

J'ai du modifier la vitesse du Linky de 9600 à 1200 bauds pour mon modèle. La cadence pour le Linky est faible (2s) ; le triac n'est pas connecté pour ce premier essai par un jour pluvieux ; je peux lire les données 

![image](https://github.com/arnaudrco/exemples/assets/90700891/d988fa0a-244e-4d9a-95ed-0b14251b45b5)

En modifiant la vitesse les données Linky apparaissent

![image](https://github.com/arnaudrco/exemples/assets/90700891/89bcc9ce-7164-41e7-9e32-82487b301ef5)

### passage du mode "historique" au mode "standard"

Mon compteur doit passer du mode "historique" au mode standard. Pour ENEDIS : Pour passer son compteur Linky du mode historique au mode standard, il faut appeler votre Fournisseur d'Electricité, et demander le passage de votre compteur Linky en mode standard, en précisant qu’il s’agit de la prestation F185 auprès d'Enedis. Cette opération est gratuite et en général, le changement est effectué dans les 24 heures ouvrées."

![image](https://github.com/arnaudrco/exemples/assets/90700891/a05bde96-19d4-4792-b8dd-842303440650)

pour le fournisseur [totalenergies](https://www.totalenergies.fr/clients/ma-conso/mon-compteur-linky/gestion-de-la-tic)

[Reférence](https://f1atb.fr/index.php/fr/2023/09/25/capteur-linky-pour-routeur-photovoltaique/)

## Utilisation d'une sonde de courant et de tension simple UxI

![image](https://github.com/arnaudrco/exemples/assets/90700891/b5a64377-ee9d-427c-b40b-b82a0048de53)

il faut trouver les bonnes valeurs de résistance ; j'ai commencé avec un oscilloscope ; l'affichage est bien pratique 

![image](https://github.com/arnaudrco/exemples/assets/90700891/567e777c-0f66-43c6-a78d-55f2467a0b62)

La sonde de courant n'est pas étalonnée ; j'ai allumé un grille pain deux fois ; la puissance est aussitôt affichée

![image](https://github.com/arnaudrco/exemples/assets/90700891/c68eba94-7d50-4623-aa83-19c9f0659171)


## Utilisation d'une sonde de courant et de tension spécifique  UxIx2

version non encore testée ; la sonde est 30 € environ ; sur le site version "UxIx2" 

![image](https://github.com/arnaudrco/exemples/assets/90700891/63541bfd-970d-4c7f-95ad-950f1fdad43e)

[routeur-photovoltaique-simple-a-realiser](https://f1atb.fr/index.php/fr/2023/10/06/routeur-photovoltaique-simple-a-realiser/)

Beaucoup de bibliothèques sont à installer ; les habitués du monde arduino vont dans outils > gérer les bibliothèques

    PubSubClient
    ArduinoJson
    OneWire
    DallasTemperature

Pour commencer, j'ai utilisé une version du code Solar_Router_V4_00_RMS téléchargeable [ICI](https://github.com/arnaudrco/exemples/blob/main/Power-router/Solar_Router_V4_00_RMS.zip) en supprimant RemoteDebug pour simplifier la prise en main, en modifiant la vitesse de Linky et en étalonnant les valeurs de références tension / courant pour UxI

Pour étalonner les valeurs de références tension et courant : je note la valeur donnée sur le site web 264 et la valeur réelle de la prise Wattmètre 234 pour mes résistances

    float KV = 0.2083 * 234 / 264 ;  // réel et relevé web
    float KI = 0.0642 * 3 / 47 ;  // réel et relevé web

# ancienne version arduino

Les panneaux solaires ou les éoliennes produisent souvent plus que je consomme en énergie ; c'était longtemps mystérieux pour moi ; avec Fred, j'ai découvert comment réaliser un dispositif pour récupérer cette énergie en surplus pour alimenter un ballon d'eau chaude ou une bouilloire  

![image](https://github.com/arnaudrco/exemples/assets/90700891/8d623a98-ce83-42e3-b5af-78c9cbea1b3c)

Montage réalisé par Fred. Le code que j'ai utilisé est [ici](https://github.com/arnaudrco/exemples/tree/main/Power-router)

![image](https://github.com/arnaudrco/exemples/assets/90700891/fb78382c-f48d-4172-bea3-e0a75043eef4)

Boîtier réalisé avec un afficheur pour avoir la puissance restituée

Le power router  utilise les unités de comptage du compteur (1 W.h soit 3600 J). "Lorsque le Power Router détecte un début d'injection via les capteurs de courant et de tension situés en entrée, à partir du seuil de seuil de 1300 J et avant que 3600 J ne déclenche une impulsion au niveau du compteur électrique (tel que décrit ci-dessus), le Power Router alimente, via un module triac situé en sortie, une résistance électrique jusqu'à ce que la puissance liée à la consommation annule la puissance liée à la production électrique". (réf 3)


nous utilisons la librairie EmonLib

https://github.com/openenergymonitor/EmonLib

## montage électrique

Je dois donner l'information de tension et de courant 

![image](https://github.com/arnaudrco/exemples/assets/90700891/66e161b1-716a-4296-8d37-c762ef5463eb)

La pince ampèremétrique

![image](https://github.com/arnaudrco/exemples/assets/90700891/9e750ec5-6a42-4b9f-8630-7ecd790d5d47)

Un Power Router est un appareil qui détecte tout dépassement d'énergie électrique de fabrication artisanale. Si c'est le cas 
plusieurs actions peuvent être entreprises :
- avec la fonction Triac : activer progressivement une charge résistive qui prendra toute la dépasser l'énergie. Cette charge doit être résistive (lumière d'edison, chaleur de l'eau, etc...) en raison 
 le facteur de puissance qui doit rester proche de 1.
- avec la fonction SSR : prévenir tout dépassement en effectuant un délestage : juste 
 avant l'injection dans le réseau électrique public, soit une charge peut être ajoutée pour augmenter 
 consommation, ou un générateur d'électricité (panneau solaire, éolienne) peut être arrêté.

L'opération est effectuée par :
- une détection de décalage entre le courant du réseau et la tension qui détecte une consommation d'énergie
 ou une injection d'énergie.
- en cas d'injection, il amorce l'absorption progressive par une charge résistive de tout dépassement de puissance
- la mesure actuelle permet l'ajustement de l'absorption
- un délestage devient actif lorsque le système est très proche de l'injection et automatiquement 
 s'arrête dès qu'un niveau de consommation est élevé.

Matériel :

- 1* Arduino Uno R3 - IDE version 1.8.7
- 1* Capteur de courant alternatif 20A/25mA
- 1* transformateur AC-AC 230V-2,5V 
- 1* LCD 1602 avec extension I2C
- 1* blindage : voir la documentation manuelle pour la mise en œuvre du câblage
- 1* module de gradation à triac avec détection de passage à zero
- 3* boutons-poussoirs
- 1* relai électronique (SSR) + 1 transistor NPN, 1 transistor PNP, quelques résistances, condensateurs... 




# Test avec un arduino

La réalisation avec un arduino demande du matériel et de la soudure ; les explications des tutos et un essai avec Fred m'ont bien aidé ; Étalonnage du routeur solaire réussi avec un appareil de 1600 W que j'allume et j’éteins

https://github.com/arnaudrco/exemples/assets/90700891/978e8f66-3cb7-4aed-821a-9cb602415a28

# Codes

Solar_Router_V4 version 9600 bauds

https://github.com/arnaudrco/exemples/blob/main/Power-router/Solar_Router_V4_00_RMS.zip

Power-router arduino : https://github.com/arnaudrco/exemples/tree/main/Power-router

# références

1) Merci à André Buhart pour son [site](https://f1atb.fr/index.php/fr/2023/10/06/routeur-photovoltaique-simple-a-realiser/)

2) Article ANUMBY de Fred

https://www.anumby.org/pv-routeur/

![image](https://github.com/arnaudrco/exemples/assets/90700891/7a7bb162-b3f0-4aa8-a43f-81131efe5a0c)

3) ptiwatt

https://ptiwatt.kyna.eu/post/2022/07/09/Construction-d-un-Power-Router-pas-%C3%A0-pas
![image](https://github.com/arnaudrco/exemples/assets/90700891/b5a64377-ee9d-427c-b40b-b82a0048de53)
4) wikipedia [pince ampèremétrique](https://fr.wikipedia.org/wiki/Pince_amp%C3%A8rem%C3%A9trique)


Pages connexes:

* [Relever-sa-comsommation-LINKY-avec-un-simple-esp](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
* [Réalisations](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Plusieurs-panneaux-solaires](https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
***
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

Pour aller plus loin sur les ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204