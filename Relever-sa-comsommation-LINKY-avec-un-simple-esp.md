8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Commencer une installation complète de [Domotique](https://github.com/arnaudrco/exemples/wiki/Domotique) n'est pas facile. J'ai réalisé un appareil de mesure autonome pour regarder travailler le Linky et relever les informations ; il n'y a pas de logiciel à développer : je paramètre une version de TASMOTA bien pratique et la sonde opto-coupleur a été simplifiée au maximum


# Capteur LINKY

Nous avons 2 fils L1 et L2 disponibles sur le bornier LINKY

![bornier](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/bornier.png)

Le schéma électrique du bornier avec les 2 fils L1 et L2 de sortie

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/TIC.png)

Nous isolons par un opto-coupleur la sortie L1 L2 venant du compteur  

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/opto817.png)

la résistance est optionnelle si vous utilisez le mode PULLUP des entrées esp ; avec une diode LED nous avons un opto-coupleur très simple qui allume la LED en présence du signal L1 L2

![image](https://user-images.githubusercontent.com/90700891/217182671-38679142-15ae-42a1-b27f-a4fae8b25ef2.png)

On peut faire plus compliqué. Le montage décrit dans le site https://miniprojets.net/index.php/2019/06/28/recuperer-les-donnees-de-son-compteur-linky/ utilise un PC814 et 2 résistances. Il est aussi possible d'utiliser les connecteurs C1 C2 pour remonter l'information si vous n'avez pas l'option heure creuse

![C1C2](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/C1C2.png)

Nous avons maintenant l'information de notre consommation. Nous pouvons aller plus loin en suivant notre consommation avec un serveur : enedis pour le compteur linky ou notre propre serveur avec Home Assistant ou Domoticz

il est préférable d'isoler le signal TIC ; j'utilise un opto coupleur avec une LED

<img width="1144" height="765" alt="image" src="https://github.com/user-attachments/assets/382cb1e9-ef24-4a93-8266-247beeb54c4d" />


# avec Tasmota

la nouvelle interface en triphasée !

<img width="360" height="296" alt="image" src="https://github.com/user-attachments/assets/dce03546-37e6-4b2a-82c8-f8605522696f" />

courbe automatiquement dessinée

<img width="1104" height="775" alt="image" src="https://github.com/user-attachments/assets/8c922d78-1963-46d0-a542-fafc00f2546c" />

pour une semaine ou 24H , les pics de consommation apparaissent aussitôt

<img width="614" height="459" alt="image" src="https://github.com/user-attachments/assets/36c2abd0-398c-4e7a-9f19-363ca90351ad" />


pour installer TASMOTA sur un micro contrôleur esp

    https://tasmota.github.io/install/

<img width="595" height="560" alt="image" src="https://github.com/user-attachments/assets/9682ebb9-344c-4641-8084-7d2bd95987e8" />

Installer le wifi

<img width="507" height="338" alt="image" src="https://github.com/user-attachments/assets/b06f4182-1d45-4dab-96ae-39ea49bb68f1" />

Faire la mise à jour Nicolas B

<img width="393" height="369" alt="image" src="https://github.com/user-attachments/assets/64ff664f-d191-49fb-aecd-376099ee19e3" />

Pour un esp32 , la mise à jour est sur le site de Nicolas ; merci les chercheurs de Grenoble !

    https://github.com/NicolasBernaerts/tasmota/raw/master/teleinfo/binary/tasmota32-teleinfo-denkyd4.bin

choisir le mode "standard" ou "historique"

<img width="385" height="281" alt="image" src="https://github.com/user-attachments/assets/4204846d-f4bd-404e-a31c-28205f15b114" />


Tasmota demande (en rouge ) de sélectionner la broche Tele RX


<img width="374" height="291" alt="image" src="https://github.com/user-attachments/assets/c7dd93cb-a951-44aa-a7bb-2f09b9fe6cfe" />

prendre teleinfo dans le menu configuration

<img width="386" height="469" alt="image" src="https://github.com/user-attachments/assets/42984745-7567-4899-80c6-a0eaa6203579" />

tasmota affiche aucune donnée tant que le signal LINKY n'est pas connecté

<img width="359" height="276" alt="image" src="https://github.com/user-attachments/assets/130e4713-fe3e-4dd6-84e7-a67b51d1cd1c" />


Le compteur LINKY peut être éloigné ;  un optocoupleur coté lINKY et un potentiomètre pour régler le niveau TIC coté esp : Valeur 890 ohms avec 50 mètres de câble ; montage coté compteur 

<img width="697" height="313" alt="image" src="https://github.com/user-attachments/assets/6e2cd8ab-96c6-434f-9b7f-594982434728" />

montage coté esp après le cable de 50 m : RX de teleinfo est réglé sur GPIO22 (flèche rouge ) ; la LED intégrée bleu clignote lorsque les 2 fils ( bleu masse et rouge GPIO22 ) sont connectés

<img width="408" height="380" alt="image" src="https://github.com/user-attachments/assets/4ed4a2a9-5458-4c8c-8b55-e18a2d92114d" />

pour ceux qui ont un oscilloscope,

<img width="502" height="468" alt="image" src="https://github.com/user-attachments/assets/4bb17fd1-124c-4257-bf72-f49493634f3b" />

a la fin d'une trame, le signal est continu 

<img width="293" height="137" alt="image" src="https://github.com/user-attachments/assets/23eb4509-634f-4c98-8250-c4fc3c962863" />



voir [LORA](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Linky)

ou avec un composant à 2€ [HC-12](https://github.com/arnaudrco/CROUS-micro-python/wiki/HC%E2%80%9012-port-s%C3%A9rie-distant)

ref https://github.com/hallard/WeMos-TIC

# capteur esp avec LINKY en mode "standard"

NB L'ancienne version de l'excellent site de Charles Hallard est obsolète mais utile pour comprendre le fonctionnement

Après plusieurs années de bons services, voici la mise à jour de la page wiki avec la mise à jour de Nicolas B ;  pour faire simple, je commence par la nouvelle version de TASMOTA
Capture d’écran du 2026-08-27 10-23-12
<img width="479" height="265" alt="image" src="https://github.com/user-attachments/assets/f8a382ef-3e08-4516-936a-2a59074fff8f" />

https://github.com/arnaudrco/exemples/wiki/Router-solaire

Le LINKY est à mettre en mode [standard](https://github.com/arnaudrco/exemples/wiki/Router-solaire#passage-du-mode-historique-au-mode-standard) ; j'ai ajouté un opto-coupleur ; à lire sur [Routeur Solaire](https://github.com/arnaudrco/exemples/wiki/Router-solaire)

![image](https://github.com/arnaudrco/exemples/assets/90700891/beb803c0-39a4-4b0b-b250-f60e8155c77f)

Le montage comprend un opto coupleur relié à un esp 

![image](https://github.com/arnaudrco/exemples/assets/90700891/c3c95a88-de33-4352-b199-c8d4e94e9edf)

il est possible d'ajouter un transistor pour avoir moins d'erreur de trame mais cela n'a pas été nécessaire même pour une distance de 50 m

<img width="222" height="247" alt="image" src="https://github.com/user-attachments/assets/71ec8cea-3c1c-453f-881d-f502a73e6aec" />

Enedis donne un relevé toutes les 30 minutes. Avec un esp, le relevé est toutes les 2 secondes et je visualise meme le fonctionnement ( créneaux tout ou rien de plus de 1000 W ) des radiateurs électriques. En vitesse lente 1200 bauds ( historique ) je n'ai pas besoin d'avoir un transistor [capteur-esp-tasmota-en-mode-historique](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp#capteur-esp-tasmota-en-mode-historique)

![image](https://github.com/arnaudrco/exemples/assets/90700891/43e0522a-8de9-4de4-b1de-280cab7f8fe3)

Le montage est adapté suivant la longueur de cable ; pour un environnement bruité je préfère un condensateur de 2 nF à une résistance de 1200 ohms 

![image](https://github.com/arnaudrco/exemples/assets/90700891/2b2c90f0-894c-4db5-8f0f-eba33602c586)

En réglant un mode particulier des broches esp (PULLUP) la résistance de 20 Kohms est optionnelle

![image](https://github.com/arnaudrco/exemples/assets/90700891/bc5ce4f6-f2c8-48a6-8ebc-3e888e22f2dc)

Je dois modifier le code mais j'aime bien avoir une indication de fonctionnement de la liaison wifi : je fais clignoter la LED qui est présente sur mon esp ( broche 2 ou 22 suivant le modèle LED_BUILTIN ) ; très pratique d'avoir un bip toutes les 2 secondes lors de la transmission des données lorsque le wifi est connecté.

# Capteur esp Tasmota en mode "historique"

Le mode "historique" est celui par défaut ; le passage en mode "standard" est [ici](https://github.com/arnaudrco/exemples/wiki/Router-solaire#passage-du-mode-historique-au-mode-standard)

## avec un module esp32

![image](https://github.com/arnaudrco/exemples/assets/90700891/12ad2065-f4d3-40f1-9a2d-4e12ef943fbd)

Nous pouvons relever notre comsommation LINKY avec un simple esp relié au compteur Linky avec un opto-coupleur PC817 ! Pour aller plus loins consulter le [github](https://github.com/hallard/WeMos-TIC)

![tasmota](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/tasmota.png)

Il faut un opto coupleur et un esp contenant TASMOTA ; en reliant L1 L2 j'obtiens aussitôt les informations de LINKY par liaison Wifi ; le montage est économique 

![image](https://github.com/arnaudrco/exemples/assets/90700891/551328b8-9b69-4a64-bb62-2813f0e31e51)


J'utilise une LED et un opto-coupleur ; l'opto-coupleur est relié sur L1 L2, le fil court de la diode LED est relié pin 1 de l'opto-coupleur , le fil long (+) pin 2 ; si j'active le mode "PULLUP", pas besoin de plus de composants si je suis à vitesse lente 1200 bauds !

![image](https://github.com/arnaudrco/exemples/assets/90700891/3f0e128e-8c09-4d04-9047-e32aee44eb03)

Amusez à lire votre consommation avec votre linky et un module du commerce esp32 

![image](https://user-images.githubusercontent.com/90700891/216813110-4615a096-0d86-45c9-92c9-67f2f46b4efe.png)

Le Linky n'est pas très simple  : la vitesse est de 9600 bauds (mode "standard") et 1200 bauds sur le Linky en mode "historique" 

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


Ma première maquette était compliquée avec plein de fils. Amusez vous à lire votre consommation avec votre linky, un opto-coupleur PC817 et un simple esp32 : nous relions les fils (blanc et rouge) L1 L2 venant du compteur Linky à gauche, l'entrée pin 23 de l'esp32 décode le signal 

![tele](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/node-tele.png)

Amusez vous à télécharger le logiciel Tasmota sur un esp en appuyant sur la touche "connect" ! Il faut un navigateur compatible avec "web browser" comme chromium. Brancher un esp sur prise USB et en même temps naviguer sur l'adresse https://jason2866.github.io/Tasmota-specials/

![install](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/install.png)

Déclarer sur la page configuration l'entrée Téléinfo Rx sur la pin GPIO13 (ou D7) pour un esp 8266 ou GPIO23 pour un esp32

![conf](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/conf.png)

Il reste à brancher le fil de téléinformation de votre compteur en utilisant LINKY 


1. [Router-solaire](https://github.com/arnaudrco/exemples/wiki/Router-solaire)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [réseau MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
* [Réalisations Énergie renouvelable](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)

Pages connexes :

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

1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)

