8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Ne pas laisser les lampes allumées ! Nous proposons des montages simples pour les tester avec le [stockage-d'énergie](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)  des [capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs) des [afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs). C'est simple de ne pas gaspiller de l'énergie

<img width="379" height="439" alt="image" src="https://github.com/user-attachments/assets/6772149f-ebae-4982-9336-fd1d2dcbebaa" />


# Interrupteurs 

Les micro contrôleurs ont des tensions très faibles et ne peuvent pas commander des moteurs ou des fortes lampes ; il existe des familles de transistors magiques qui commutent de très forts courants avec une entrée ne réclamant aucune puissance ; découvrons les MOSFETs !

<img width="334" height="151" alt="image" src="https://github.com/user-attachments/assets/068d26ce-7246-4ec7-9cc6-47fd499fa031" />

un transistor MOSFET sert d'interrupteur pour du courant continu : N ou P suivant la polarité


<img width="264" height="191" alt="image" src="https://github.com/user-attachments/assets/332edd6f-c8de-4b10-9f9b-2083a044ffdf" />

## Interrupteur solaire

Voir la réalisation dans [éclairer-un-chemin-de-nuit](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie#batterie-pour-%C3%A9clairer-un-chemin-de-nuit) sans secteur 220 V 

La tension d'entée est de 24 volts ; pour le test j'ai pris 2 ampoules de 12V en série ; réalisation sur une plaquette sans soudure avec un transistor MOSFET et une résistance photovoltaique :

<img width="253" height="182" alt="image" src="https://github.com/user-attachments/assets/30b45f07-2f58-4310-9d1e-edc594224e81" />

Une petite plaque epoxy sert de support. La resistance sensible à la lumière est à droite 

<img width="722" height="405" alt="image" src="https://github.com/user-attachments/assets/9b923ae9-5f95-42f0-b6cd-f1770879eec1" />

## Schéma électrique

<img width="361" height="413" alt="image" src="https://github.com/user-attachments/assets/15a0181e-c18f-41e6-8d10-3f8824e3caa8" />

Un potentiomètre de 100 K ohms règle la sensibilité à la lumière ; le montage a été réalisé dans une boite hermétique. Merci Étienne pour le schéma simplifié 

## commande de moteur

<img width="360" height="247" alt="image" src="https://github.com/user-attachments/assets/3a2198e0-95d0-4b84-9a30-342995f8b862" />

Les moteurs sont très intéressants avec une commande de hachage  appelée PWM : le cours d'électricité donne une belle illustration des modes de fonctionnement pour faire varier le régime

<img width="650" height="518" alt="image" src="https://github.com/user-attachments/assets/bbb9f4b5-32bf-453a-ac04-427fc759b211" />

# références

[éclairer-un-chemin-de-nuit](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie#batterie-pour-%C3%A9clairer-un-chemin-de-nuit)



