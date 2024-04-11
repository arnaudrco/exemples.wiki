8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

Venez discuter au repair café de robotique ! Pas facile de répertorier tous les projets réalisés ou les animations pour apprendre à utiliser un [réseau-de-neurones](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones), ou à [programmer en Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)

# Odométrie

Ce n'est pas si facile parce que les 2 moteurs ne sont pas identiques. J'ai voulu voir si un robot pouvait se diriger avec uniquement une roue codeuse ; avec des élastiques pour éviter les glissements et une petite correction de l’asymétrie des moteurs cela marche ; pour sortir d'un labyrinthe, rien de mieux que de compter ses pas !

![image](https://github.com/arnaudrco/exemples/assets/90700891/69e879ef-0a8e-4369-ba5d-7814dca56a68)

j'ai simplifié avec un arrêt complet l'algorithme PID : erreur - erreur_précédente = 0

![image](https://github.com/arnaudrco/exemples/assets/90700891/70cf8e38-4bc8-48ff-bcdf-02a3f811a9c3)

commande = Kp * erreur + Ki * somme_erreurs + Kd * (erreur - erreur_précédente)

Le capteur optique est branché sur une broche et crée une interruption ; pour le module esp8266 j'utilise ICACHE_RAM_ATTR pour mettre en ram la routine d'interruption ( isr ) 

![image](https://github.com/arnaudrco/exemples/assets/90700891/754be7bb-0098-43b0-a1d7-8ede001d27dc)

Code disponible [ICI](https://github.com/anumby-source/developpement-voiture/tree/main/odometre)

# Segway de Francis

Engin à deux roues motorisées avec pilotage avec capteur IR et deux servomoteurs dont le potentiomètre est débrayé afin d'être multitours et pilotables en vitesse et sens de rotation.

![image](https://github.com/arnaudrco/exemples/assets/90700891/3d78f7b7-5463-4c1d-a69d-b9f5580fcb05)

Les roues sont faites avec des compacts disques de récupération et des bandes noires pour faire de l’odométrie.

![image](https://github.com/arnaudrco/exemples/assets/90700891/fc99f579-4733-467f-9b11-6a40dd2b3e82)

Voici le processeur puce MC146805 ou 68hc05

![image](https://github.com/arnaudrco/exemples/assets/90700891/9854c047-c6d7-46c2-94dc-9bf5f45fae08)


# robot pendule de Gilles 

Peut-on tenir en équilibre sur 2 roues ? oui avec un peu d'électronique !

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/63dfe6d9-d17a-4837-a77d-9f4f711e3915)


Le robot équilibriste se maintient droit avec seulement 2 roues : c'est un "pendule inversé" réalisé par Gilles D en version moteur DC 


![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/6045b667-459b-44fa-9b4f-e7e6fedfad06)

Version avec moteur pas à pas

![image](https://github.com/anumby-source/developpement-voiture/assets/90700891/44f1b367-aa6f-43fa-ae70-1c46e540bde7)





* [réseau-de-neurones](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Robot vocal](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Serveur Web en micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
1. [Tableau de correspondance GPIO](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Tableau-de-correspondance-GPIO-pour-esp-NodeMCU)
1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki#developpement-voiture)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)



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