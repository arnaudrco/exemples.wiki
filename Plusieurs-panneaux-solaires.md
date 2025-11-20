8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# Panneau solaire sur balcon

le montage de plusieurs panneaux semble compliqué ; installation de Claudine avec 2 panneaux en série ; dans la même résidence une installation avec 8 panneaux a été réalisée !

<img width="859" height="666" alt="image" src="https://github.com/user-attachments/assets/60170d95-eb22-41ce-bbcf-fe53dc2a5378" />


# Kit Panneaux solaires pour maison

Kit de 2 panneaux solaires avec un micro onduleur installé en Touraine

<img width="360" height="384" alt="image" src="https://github.com/user-attachments/assets/92ddf4c2-5396-4339-946a-a6a5dda7d81c" />

# Panneau solaire de jardin

La pose d'un panneau solaire de jardin est soumise à des ombres partielles défavorables à un bon rendement. Nouveau support en hauteur : Puissance doublée grâce a 2 planches de récupération, 4 écrous, un bout de corde. C'est un montage low tech.

![image](https://github.com/arnaudrco/exemples/assets/90700891/91da8e3e-ebc3-4a38-b539-a0b920ad0bf0)

# Panneau solaire pour parking

Comment trouver un emplacement pour un panneau solaire ? Partout ! J'ai même vu un modèle pour parking

![image](https://github.com/arnaudrco/exemples/assets/90700891/328dd87d-358f-4518-a485-a3ed69cfd942)


![image](https://github.com/arnaudrco/exemples/assets/90700891/9fe219b5-04a5-4bde-abf5-a62ec75a7aa5)

climat-synthese-vulgarisee-giec du 6ème rapport du GIEC [source](https://theshiftproject.org/article/climat-synthese-vulgarisee-giec-wg3-shifters/)

# Plusieurs expositions avec un seul panneau 

Avec un bout de tapis de plage, j'ai un beau miroir

![image](https://github.com/arnaudrco/exemples/assets/90700891/69976978-361f-4e82-997f-d1f6d35e8fa5)

# panneau souple ou panneau rigide

Test comparatif entre monocristallin en support plastique et en support rigide : j'ai testé les deux ! Ils étaient équivalent s en plein soleil au début de la mesure : le rendement est très sensible à la chaleur. Les deux panneaux donnent 300 mA sur un ampèremètre pour le rigide et 100 mA pour le support plastique qui devient chaud

![image](https://github.com/arnaudrco/exemples/assets/90700891/6912bc23-9ef8-49fe-ab4a-29afde8a80d9)

Les panneaux standards font 2 m2 environ. Ils sont plus difficiles à poser pour une [installation-sur-le-toit](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable#installation-sur-le-toit). En associant deux panneaux rigides de 50 cm, la puissance produite est de 150 à 200 W

![image](https://github.com/arnaudrco/exemples/assets/90700891/79a03aae-2209-40b4-b211-905e014f032e)

# analyser sa consommation électrique 


La consommation électrique d'une maison est composée de nombreux appareils dont un petit nombre consomme l'essentiel. Ici j'ai relevé sur une journée d'été une forte consommation à 18H pour l'allumage du chauffe eau et d'un lave vaisselle. L'unité est en KWh sur le graphique. Avec plusieurs panneaux solaires, je peux chauffer l'eau pendant la journée et stocker de l'énergie très facilement pour réduire le nombre de barres à droite !

![image](https://github.com/arnaudrco/exemples/assets/90700891/aab80b11-4918-407e-9a34-74396ec27302)

Il est possible d'avoir plusieurs panneaux solaires : j'ai testé le mélange de 2 panneaux solaires ( polycristallin et monocristallin) 

![image](https://github.com/arnaudrco/exemples/assets/90700891/a0934d2d-854a-42f8-b1a9-5d1419b959c6)

Le polycristallin a un rendement moindre mais une empreinte carbone plus faible et une durée de vie plus [longue](https://1stsunflower.com/fr/Panneau-solaire-poly-VS-panneau-solaire-mono-id48963487.html ). 

Pas besoin de micro onduleur : avec une diode et un simple convertisseur de tension [buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck) à moins de 15€ : ça marche ! Le montage est rudimentaire, il n'y a pas de stockage par batterie, pas de régulateur PV, pas d'onduleur : c'était le but. Le ballon d'eau chaude consomme 2.4 KWh par jour soit une puissance continue de 100W ; le réglage de la tension maximale est prévu pour ne pas dépasser ce seuil : 90V donne 160 W qui évidemment ne sont pas atteints toute la journée ; l'objectif est d'avoir le plus de production pour auto produire le plus longtemps avec plusieurs expositions. 

![image](https://github.com/arnaudrco/exemples/assets/90700891/427e7580-c4dc-40c0-b92a-24126d7caf34)
Le panneau solaire (PV) fournit une tension de 30V environ qui sort vers une résistance du chauffe-eau (BECS) à 90V environ après le convertisseur de tension. Le convertisseur placé dans une simple boite en fer :

![image](https://github.com/arnaudrco/exemples/assets/90700891/97ad7826-b2fb-4b64-a9b4-f46029fdb3f7)

Le "mix" énergétique est aussi possible avec plusieurs sources d'énergie comme des éoliennes et de panneaux en utilisant des diodes pour éviter les retours de courant traité [ici](https://github.com/arnaudrco/exemples/wiki/Eolienne)

![image](https://github.com/arnaudrco/exemples/assets/90700891/345ec858-be2a-468e-8246-e6e56a9ec9ea)

avec des panneaux mono et poly les tensions sont différentes : 40 V et 35 V respectivement en tension crête ; une diode évite le retour de courant du poly vers le mono 

le convertisseur délivre des impulsions de forte tension en sortie : nous pouvons le régler jusqu'à 100 V pour ce modèle 

En entrée, la tension des 2 panneaux varient fortement avec une amplitude de 16 V ; le maximum de tension est de 30 V environ : c'est un phénomène de pompage de la tension. J'ai placé le convertisseur dans une boîte en fer
![image](https://github.com/arnaudrco/exemples/assets/90700891/84a73d48-f8ee-4a53-85e9-e1bc2593c459)
Le pompage peut être réduit. Une forte capacité ajoutée avant la diode en entrée de chaque source réduit l'amplitude de cette modulation parasite. Un condensateur de 1000 micro Farad donne de bons résultats. Sur l'oscillo le pompage est d'amplitude 16V avec un panneau lorsque le buck (100V max) s'arrête puis repart et l'efficacité chute  ; un deuxième panneau 30V est relie via une diode anti-retour de courant vert le mono 40 V et le pompage est fortement réduit ; l'installation est un peu plus lourde mais en mettant 3 panneaux dont deux souples monos ( un mixte 12V +15 V dont les courants nominaux de fonctionnement de 3A sont très proches ) et 2 petits bucks (50V max réglés pour chacun à 30V et 37V) je maîtrise le rendement sur la journée 

![image](https://github.com/arnaudrco/exemples/assets/90700891/7a8b34bd-128e-4c29-ba37-0efe8af7e698)

Plusieurs panneaux solaires vont aussi bénéficier de différentes expositions : un panneau mal exposé à l'ouest le matin va compléter le soir la production d'énergie en [autoconsommation](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)

![image](https://github.com/arnaudrco/exemples/assets/90700891/48a6f5ea-2030-4c41-a4c2-edbf520c62b1)

le rendement d'un panneau chute fortement avec la température : la production est meilleure en hiver. C'est intéressant de mixer des sources d'énergie et d'avoir plusieurs expositions sensibles à la chaleur. En mouillant les panneaux pour les laver la puissance qui plafonnait à 100 W a augmente de 50 W avec la baisse de température de l'évaporation de l'eau ! 

![image](https://github.com/arnaudrco/exemples/assets/90700891/d1cc3d33-1b2a-42d2-b2e8-faef85136b51)

Je mesure la puissance produite 200 mA sous 31 V soit 6 Watts ajoutés aux autres. Le panneau solaire poly est a l'ombre mais l'après midi il se rattrape !

![image](https://github.com/arnaudrco/exemples/assets/90700891/389a5d19-e4e6-4131-ba73-e04c1bce2e33)

# panneau polycristallin sur un micro onduleur

Branchement de 2 panneaux solaires différents. Les deux panneaux ont des tensions très différentes. Pour ajouter un panneau polycristallin et panneau souple sur un micro onduleur je prends un convertisseur de tension réglé sur le panneau ayant la plus forte tension (panneau souple de 40 V).

![image](https://github.com/arnaudrco/exemples/assets/90700891/cf88bcb1-83de-428c-8e9e-149da8505805)

Zoom sur la tension : Toujours un pompage du convertisseur 10 Hz environ avec une amplitude de 13 V. L'adaptation de tension est efficace !

![image](https://github.com/arnaudrco/exemples/assets/90700891/0b5f32f3-c136-4f37-ae88-56e8a220cf6a)

l'affichage fluctue mais reste lisible ; le convertisseur à 10 euros a été installé dans une belle boite de la cote de nacre

https://github.com/arnaudrco/exemples/assets/90700891/1cfe1388-1c9f-4fec-ab4b-6f1578dca718

La découpe a été faite après avoir réalisé un perçage de 20 mm  

![image](https://github.com/arnaudrco/exemples/assets/90700891/9c7c0a3f-92d9-4ae7-ac8b-7909499d8283)

# plusieurs convertisseurs

Un convertisseur a plusieurs modes de fonctionnement

![image](https://github.com/arnaudrco/exemples/assets/90700891/aaaa98c0-6221-45a6-a37f-a4f65ffa3eb6)

Mon convertisseur limité la tension d'entrée. En fonction de la puissance disponible en entrée, la LED de limitation de la tension d'entrée indique : 

![image](https://github.com/arnaudrco/exemples/assets/90700891/0769e352-5297-46f9-a473-112cd2fdf771)

En fonction de la  tension en entrée

* blocage du convertisseur  LED tout le temps allumée
* clignotement de la LED de régulation
* zone stable LED éteinte

La zone intéressante est la zone verte : le rendement est le meilleur ; si nous réduisons la tension en sortie, la zone verte devient plus importante

![image](https://github.com/arnaudrco/exemples/assets/90700891/0307bc4f-79fe-409f-b5d0-7ce348e8f614)

Essais en cours : Pas facile à régler mais avec 2 étages de conversion le pompage de tension est réduit

![image](https://github.com/arnaudrco/exemples/assets/90700891/147d5cc9-f603-4a21-94df-182a5a1f1cd2)

La tension de sortie est réglée à 50 V pour le premier et 90 V pour le deuxième ; la tension de démarrage du deuxième est réglée un peu plus haut pour qu'il ne se mette en route que si le soleil est suffisant ; une diode est placée entre la sortie 50 et 90 V et ça marche !

![image](https://github.com/arnaudrco/exemples/assets/90700891/b58d7bd4-956e-46f2-b8ae-8c97f9a90aba)

Pour aller plus loin [Convertisseur-de-tension-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)

# références

Référence donnée par Jérôme d'un site offrant des Low-tech Solutions https://solar.lowtechmagazine.com/

![image](https://github.com/arnaudrco/exemples/assets/90700891/f7f3b895-bbd5-4b36-af0d-901ef6929070)

avec des constructions simples

![image](https://github.com/arnaudrco/exemples/assets/90700891/986eb80e-18c5-4ec6-9485-2bbdd12d54a1)


Guy Séguier, Électronique de puissance, 7e édition, Paris, Dunod, 1999.

https://fr.wikipedia.org/wiki/Convertisseur_Buck

Francis à Bures n'a pas fait de mesures rigoureuses sur son installation car le matériel tuya utilisé a un fonctionnement très aléatoire : Je peux seulement mentionner qu'en hiver, je renvoie 1 à 1,5kwh par jour. En été je suis autour de 2kwh par jour qui correspond au max que je souhaite réinjecter : c'est ma consommation talon journalière. L'excédent est stocké et sert les jours nuageux. J'ai 14 panneaux de 200w à 250w disposés au niveau du sol dans diverses orientations et reliés en parallèle avec des diodes. En été cela représente de l'ordre de 10% de ma consommation journalière J'ai à peu près 4,5 kwh de stockage avec des batteries en fin de vie. 
* 60Ah en lithium/phosphate de fer
* 30Ah en NIMH
* 90Ah en plomb
Le tout sous une tension de 24 à 28v selon le niveau de charge.

## retour d'expérience de Fred 
Ballon coupé du secteur pendant 1 semaine, mais avec PV routeur et un beau soleil toute la semaine.
J'estime que le PV routeur a renvoyé environ 500 à 700wh par jour.
En rentrant l'eau du robinet était très chaude.
Au bout de 7 jours, j'ai mis le ballon d'eau chaude en chauffe sur secteur et il a consommé 1.2KWh seulement pour remettre les 100L à 55°C. Autant qu'après 24h sans chauffe alors que je ne le chauffe qu'une fois toutes les 48h normalement.
Donc très content du PV routeur et de sa dérivation vers le le ballon d'eau chaude.

pour aller plus loin lire l'article https://www.anumby.org/vous-avez-dit-low-tech/ ou https://www.anumby.org/mix-energetique-a-lanumby/

* [Réalisations à Bures](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations à Orsay](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)
* [Connaitre-sa-consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204) et le wiki lowtech en préparation [ici](https://github.com/arnaudrco/visio/wiki/Low-Tech)