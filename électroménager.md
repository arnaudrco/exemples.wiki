8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organisation et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

# Vers un wiki de la réparation 

wiki de la réparation à partir de Docu wiki

Le wiki actuel github ne contient pas de moteur de recherche mais je cherche à mettre en œuvre un wiki de la réparation sous docu wiki avec le Repair Café [RCP5](https://rcp5.ouvaton.org/formation-documentation) et l'académie ARR de [Gif](https://www.ville-gif.fr/8-10321/agenda/fiche/ateliers-repair-cafe.htm). Docu wiki est doté d'un moteur de recherche sur toutes les fiches de réparation

# Base de données Orsay, Palaiseau, Saclay

Lire l'article https://www.repaircafe-orsay.org/nouvelle-application-testee-a-la-ressourcerie/

dans la base de données des réparations les réparateurs du Repair Café Orsay ont accès à un retour d'expérience  ; j'ai commencé à documenter un wiki ; souvent des réparations sont très simples une fois le démontage effectué comme pour ce fusible  

<img width="718" height="544" alt="image" src="https://github.com/user-attachments/assets/27fd5656-eee9-4c38-aff1-975b2bf866f4" />



# Lave vaisselle

Commentaire de Jacques lors d'un echange à distance : Vérifier que l'eau arrive bien Hum! Pour l'arrivée d'eau, certains lave-vaisselles ont un système anti fuite ou débordement sur le tuyau d'arrivée d'eau. Regarder  si le problème ne viendrait pas de là ? quel code défaut est affiché, si l'ordre d'ouverture fermeture de l'électrovanne arrive bien . Vérifier que l'électrovanne fonctionne ou pas [...]

Le "lave vaisselle ne chauffe plus" est une panne fréquente. Une résistance sert pour le chauffage ( de l'ordre de 50 ohms ). Le remplacement de la pièce a été réalisé avec succès

<img width="535" height="757" alt="image" src="https://github.com/user-attachments/assets/eaed8f2a-2c7e-43cc-b921-2f13ac026b25" />

Pour démonter et surtout remonter les tuyaux de la résistance chauffante il faut une pince coudée spéciale. En général il y a peu de place pour y accéder et j'ai pris un serre joint.

<img width="460" height="416" alt="image" src="https://github.com/user-attachments/assets/ad5c7525-fe7e-4725-80a2-a5a1cc85d907" />

Le modèle vendu en pièce détaché est souvent fourni avec un  serre joint à vis

<img width="150" height="218" alt="image" src="https://github.com/user-attachments/assets/c9adc20d-2f0c-48bc-a6df-913f8ff55166" />



# Réparation de téléviseurs

"Cet appareil ne contient aucune pièce réparable par l'utilisateur " affiche TECHWOOD sur ses téléviseurs. Nous avons souvent des écrans de grandes tailles. Après un certain nombre d'années le service après vente constructeur refuse de reprendre des appareils. Cela représente des dizaines de kilos de déchets d'équipements électriques et électroniques sensibles (DEEE). L'appareil TECHWOOD que j'avais démonté restait obstinément noir sans aucun affichage. Et il a pu être réparé !

![image](https://github.com/user-attachments/assets/d359740d-4cb0-4a2f-8e62-8dbc5caad72c)

Voici la carte d'alimentation vue de dessous. En trait rouge un pont de résistances installés sous une des 2 selfs de filtrage. Après cette self, le pont de diodes devait sortir une tension d'environ 400 V ( trait bleu ).

![image](https://github.com/user-attachments/assets/845a6a06-af39-432e-b610-319971493ca8)

Après de nombreux tests et échanges avec un réparateur expérimenté, il a suffit de remplacer la self de filtrage pour le faire redémarrer. Ce n'est pas évident mais Michel est venu se former à la réparation à Orsay.


# Réparation de four

Témoignage de Gilles : Petit retour technique sur nos investigations de samedi : Le four avait une fuite de courant à la terre (au châssis métallique du four) qui déclenchait le disjoncteur quasi instantanément dès qu'on le mettait sous tension 230v AC. Au multimètre on lisait une résistance de 4 M ohms entre phase ou neutre et terre ( qui équivaut à une fuite de moins de 1 mA, indétectable par le disjoncteur). En débranchant la résistance de chauffe du bas, la fuite à la terre devenait nulle (résistance infinie). Conclusion : une petite fuite de courant mesurée à l’ohmmètre peut en cacher une grande en utilisation avec une tension d'avalanche entre 2 V et 230 V ( comportement de type diode Zener ) . Un ancien appareil de mesure de résistance de fuite : il génère une tension de 500 V et il marche toujours

![image](https://github.com/user-attachments/assets/71114668-6992-4f08-baf6-f31d441b9037)


Comment avons nous réparé tous les appareils électroniques et électroménagers ? Certains bénévoles demandent des explications sur un type de matériel : j'ajoute au fil de l'eau les références aux tutos ou des fiches à compléter sur des réussites  comme les [Plaques-à-induction](https://github.com/arnaudrco/exemples/wiki/Plaque-%C3%A0-induction) 

Dans repair café il y a aussi réparation des [machines à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9) ! Ce n'est pas toujours simple ; mais cela ne fait pas peur aux réparateurs qui ne comptent plus leurs succès !

# Mixer

Un mixer qui ne coupe pas !  C'est dommage et la réparation a été simple ; affûtage de la lame : la lame a été repositionnée et testée sur un fruit dur 

![image](https://github.com/user-attachments/assets/7b45db4c-3411-4435-8039-90dfc2029ea6)

# Réparer à distance

avec un peu de matériel et un téléphone, j'ai pu aider à la réparation : les résistances sont souvent en panne mais avec une mesure avec un multimètre elles ont été mises hors de cause ; un petit nettoyage des cosses du thermostat et le four remarche ! 

![image](https://github.com/arnaudrco/exemples/assets/90700891/0853b936-98e0-4bf7-a602-3754a4631a2d)

voici le thermostat qui était en panne


![image](https://github.com/arnaudrco/exemples/assets/90700891/c7d9c790-dec1-47b6-9b18-a311253bff64)


# Micro onde et alimentation à découpage

Tous les jours des appareils sont jetés et certains repair cafés les refusent. Il faut être attentif à l'appareil et prendre des précautions électriques. Nous avons réparé de nombreux appareils avec des alimentations de puissance comme les micro-ondes : plus d'une vingtaine de micro-ondes dans notre base et encore certaines réparations élémentaires n'ont même pas été notées dans [réparer-un-micro-onde](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde) !

![image](https://github.com/arnaudrco/exemples/assets/90700891/db11995c-1f7e-4612-b767-c0febc674a45)

Quelquefois c'est assez mystérieux !

![image](https://github.com/arnaudrco/exemples/assets/90700891/e171165a-d4a9-4c80-ab32-db5f6b93709c)

Avec un fusible ou un magnétron il repart

![image](https://github.com/arnaudrco/exemples/assets/90700891/7eaf9bf4-66e7-44cf-9023-43c3f3fcc5a5)

A regarder dans les références en fin de page

![image](https://github.com/arnaudrco/exemples/assets/90700891/21aa2c44-f48a-4270-a156-2ba3949fd6fc)


# Radio réparée

![image](https://github.com/arnaudrco/exemples/assets/90700891/0364fdb8-0cfa-4b8a-afdf-9f52a91c4526)

souvent je rédige des pages en invitant le public a venir discuter au repair café : le repair-café a deux facettes avec la réparation et l'accueil ; à côté de la recherche de solution "Diagnostic du réparateur" venez découvrir l'esprit de solidarité de notre café d'Orsay avec ce "retour d’expérience" 

Diagnostic du réparateur : Piste décollée sur le circuit imprimé au niveau du connecteur d'alimentation. Soudure refaite.

retour d’expérience : Elle était bien, cette petite radio sur la table de nuit dans la chambre de maman à l’Ehpad. Une Sony. Mais après avoir rendu de nombreux mois de service sur secteur, elle ne fonctionnait déjà plus que sur piles. Jusqu’à ne plus fonctionner du tout. J’ai donc contacté le service après-vente de la marque. Après des difficultés d’accès au bon service, j’ai été en contact téléphonique avec un expert de la marque. J’ai reçu comme réponse, « il ne vous reste qu’à en racheter une nouvelle ! » et de me communiquer le lien pour un nouvel achat.

Fort heureusement, il y a le Repair Café! J’y suis allé samedi matin avec le poste défectueux. J’y ai été très bien accueilli. La première étape a été d’ouvrir le poste. Avec patience, et un peu d’outillage adapté, nous arrivons au niveau de la carte électronique. Le temps ayant passé, Gilles prends en main le poste et le traitera ultérieurement. Dès le mercredi, je reçois le message. « la radio est réparée ! Un faux contact dû à une pastille de cuivre décollée sur le circuit imprimé du connecteur d’alimentation. »

La petite radio va pouvoir passer le reste de sa vie sur la table de nuit. Merci et vive le Repair café.

Bravo à l’équipe et félicitations pour l’initiative. 

Gérard Ducrotoy 

# réparer un appareil qui fait disjoncter le compteur électrique

Une machine à repasser fait disjoncter le compteur : Gilles et Yann commencent à vider l'eau de la cuve. Il faudra sécher la pièce qui présente une résistance vers la masse de l’ordre de 200 K Ohms ou la remplacer ( une électro-vanne ici )

![image](https://github.com/arnaudrco/exemples/assets/90700891/23f33dfb-08f6-43fe-9b3a-dd2ef187aaf4)

Réparer un appareil qui fait disjoncter le compteur électrique est difficile ; pour un grille pain des miettes carbonisées font un contact électrique ; les fours sont souvent en panne après un nettoyage qui a introduit de l'eau ; au repair café nous prenons des précautions avec notre [table-isolée-électriquement](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique#table-isol%C3%A9e-%C3%A9lectriquement)

![image](https://github.com/arnaudrco/exemples/assets/90700891/2e762a8f-aaaa-4d71-b4b9-7d8bd9cfb3ce)

avec un multimètre je mesure la résistance entre le fil de terre ( en jaune ) et les fils L et N ( brun et bleu )

![image](https://github.com/arnaudrco/exemples/assets/90700891/74cd0645-ba34-4af9-847b-e73cba6f609c)



En remontant le circuit électrique je cherche la pièce à changer ou à déshydrater  : souvent de l'eau ou de l’humidité qu'il faut éliminer ; pour les smartphones qui ont pris l'eau un tupperware de riz ou du dessicant marchent quelquefois ; pour des pièces métalliques un passage à four doux entre-ouvert pour dessécher lentement. La résistance de fuite est systématiquement à contrôler après. 


# Agrafeuse électrique ou manuelle 

![image](https://github.com/arnaudrco/exemples/assets/90700891/2f077f48-cc9d-4899-a2df-68fec35dfee5)

Un bon coup de marteau et elle repart

# Démontage des appareils

Un ventilateur qui ne tourne plus ? Venez le réparer avec nous

![image](https://github.com/arnaudrco/exemples/assets/90700891/7d394bc8-46f4-4448-b750-15185dfe8c88)

Le démontage des appareils est souvent difficile : l'ouverture est la moitié du travail de réparation . Le constructeur du ventilateur Bionaire avait ajouté une vis pour empêcher l'ouverture sans un outillage spécifique.

![image](https://github.com/arnaudrco/exemples/assets/90700891/d60f7c7f-c14d-4c3c-a781-d42fa48b7974)

Voici le tournevis à employer

![image](https://github.com/arnaudrco/exemples/assets/90700891/cd041a22-f3e2-4c2b-afbf-ff07b79855bd)


# Réparer l'irréparable

Il y a un an, ce lave linge était tombé en panne. Le propriétaire fait appel à un professionnel qui se déplace, démonte la machine et la laisse en plan, facture son déplacement et annonce qu'il reviendra parce qu'il faut changer la pièce. Il n'est jamais revenu

![image](https://github.com/arnaudrco/exemples/assets/90700891/b3e412c3-ee43-475e-80bf-64c7a1fac67e)

Le programmateur du lave linge

![image](https://github.com/arnaudrco/exemples/assets/90700891/1432e8fc-6a2a-426a-9f8d-6f58172eed6d)

sur les sites de réparation, la pièce coûte plus de 150 euros

![image](https://github.com/arnaudrco/exemples/assets/90700891/fd68e579-532c-4e7d-893c-93f10797e046)

En fait, le programmateur est réparable. La panne est trouvée !

![image](https://github.com/arnaudrco/exemples/assets/90700891/91601f81-e69c-4b32-a931-898f631963d5)

## La loi AGEC.


Montant de la prime réparation électroménager : Le bonus réparation équivaut à 20% du coût total de la réparation. Il prend ainsi la forme d'une aide financière, dont le montant oscille entre 10 et 45 euros selon le type d'appareil à réparer. Lire [loi-agec-quelles-mesures-en-vigueur-au-1er-janvier-2022](https://institut-economie-circulaire.fr/loi-agec-quelles-mesures-en-vigueur-au-1er-janvier-2022/)

![image](https://github.com/arnaudrco/exemples/assets/90700891/afaf9e72-9d08-4f2f-8a01-95a78050924e)

Cela n'empêche pas de prendre des marges confortables sur les pièces détachées et les professionnels indélicats. Prenez vos réparation en main.

# Une application bien pratique

Les objets réparés sont répertoriés dans notre application libre kawapp : les appareils électroménagers arrivent en tête ! 

![image](https://user-images.githubusercontent.com/90700891/230577466-baf0453d-b84e-482e-968a-e0ac81e26ac6.png)

# Petit électroménager de faible puissance

## aspirateurs

Les aspirateurs sont souvent difficiles à ouvrir ; avec un simple tournevis, en démontant la brosse, j'ai pu réajuster le collier pour remettre en place le tuyau

![image](https://github.com/arnaudrco/exemples/assets/90700891/c04a50bd-d561-48cd-99b1-dea7debbda60)

D'autres cas sont plus difficiles ; pour accéder au moteur en dépannage à distance nous échangeons des photos ; ici nous avons au centre la pièce en cuivre qui alimente en électricité la pièce mobile du moteur ( rotor ).

![image](https://github.com/arnaudrco/exemples/assets/90700891/dff5b383-52d3-4ad3-ae0c-345f3a900897)



![image](https://github.com/arnaudrco/exemples/assets/90700891/3ac19bbd-467e-4953-87cf-25b1faee6a27)

Voici un aspirateur arrivé au repair café en panne ; après démontage, il était vraiment sale à l'intérieur :
j'avais tout nettoyé, sauf un élément, l'axe de la brosse.
la rotation de la brosse était freinée par des cheveux, nombreux, mais cachés, et le moteur d'entraînement n'arrivait probablement pas à actionner la brosse. 
une sécurité devait entrer en fonction, coupant l'alimentation de l'aspirateur.
maintenant, cela fonctionne, 

## Blender

dans l'application libre fabriqué par le Repair Café d'Orsay (kawapp) les pièces détachées à commander sont toutes répertoriées et c'est une mine de renseignements 

![image](https://user-images.githubusercontent.com/90700891/230578070-fb918d15-6aa8-4e10-9b1a-30d4989a74bf.png)

Réparation d'un blender : il a fallu sortir l'axe avec un arrache moyeux, dézinguer les restes de roulements et du joint, prendre les côtes , commander les pièces 

![image](https://user-images.githubusercontent.com/90700891/230579035-485bda3a-4258-4cf5-87ad-d71c18e150a8.png)

voilà le résultat

![image](https://user-images.githubusercontent.com/90700891/230425515-f65e781b-6836-4808-a84a-0989ef556dea.png)

article dans le blog [ici](https://www.repaircafe-orsay.org/1360-2/)

## petits moteurs

###  Condensateurs de filtrage

Ces condensateurs sont identifiés comme étant soit de classe X (placé entre phase et neutre), soit de classe Y (placé entre phase et terre), et suivi d'un chiffre qui indique la tension maximum impulsionnelle :
- X1 supporte une pointe de 4 kV max
- Y1 supporte une pointe de 8 kV max
- X2 supporte une pointe de 2,5 kV max (généralement ce sont ceux qui équipent nos machines)
- Y2 supporte une pointe de 5 kV max
Ils ont aussi une tension de service, généralement 250 ou 275V. Autant choisir la tension la plus élevée si elle est disponible.

Donc en cas de remplacement, il est essentiel de remplacer ces condensateurs par un composant de même classe X ou Y selon sa position.

Cf les recommandations du site pour les condensateurs de filtrage https://forum.system-cfg.com/viewtopic.php?t=8499 

![image](https://user-images.githubusercontent.com/90700891/224280626-0ab97a69-bd58-4c20-b049-77ff8bd8594e.png)


## Pèse personne

Radio, pèse personne, appareils à moteur sont souvent facilement réparables
 
![image](https://user-images.githubusercontent.com/90700891/212872339-c8125de9-b869-46c4-ab2b-18477c6f683e.png)

Les piles restants dans les appareils coulent et abîment les connecteurs. Pour ce pèse personne en panne, nous avons trouvé des contacts oxydés et ajouté un cable électrique https://www.repaircafe-orsay.org/pese-personne-en-panne/

![image](https://user-images.githubusercontent.com/90700891/212870512-b70d239a-9e80-4f86-9a73-1ec30a59bb12.png)

Les boutons poussoirs d'une radio ne fonctionnent plus et on ne peut plus changer de station.  C'est gênant ! Les piles ont coulé à l'intérieur de l'électronique. Avec une pompe à dessouder, cet interrupteur poussoir a été démonté et changé. La radio remarche !

## extracteur de jus

voir le récit de la réparation sur https://www.repaircafe-orsay.org/reparations-reussies-au-proto-204/

![image](https://user-images.githubusercontent.com/90700891/214869531-f6560ea6-968a-4536-b9c0-cf8ce67fcf30.png)

# Petit électroménager de forte puissance

## Fer à repasser

Des appareils de forte puissance fonctionnent à haute température 

Après démontage, la panne électrique est très visible

![image](https://user-images.githubusercontent.com/90700891/216788498-a0cc8bac-f194-4b31-a76a-4f28a9556513.png)

Les contacts sont réparables ; avec une brosse métallique ou une lime en papier emery l’oxydation est nettoyée. la soudure ne tient pas à la chaleur : la cosse doit être refermée autour du fil

![image](https://user-images.githubusercontent.com/90700891/216769839-d0c5f01a-1d8e-48cc-b8d4-2c6435f7d378.png)

## Grille pain

https://www.repaircafe-orsay.org/il-ny-a-pas-dage-pour-se-lancer/

![image](https://user-images.githubusercontent.com/90700891/216788617-96def5f2-af1a-4a93-936a-0f915210f614.png)

La panne était dans la carte de commande de l'électro aimant pour remonter les grilles automatiquement.

![image](https://user-images.githubusercontent.com/90700891/218266507-fecdb7b4-7edd-4d9f-932f-d561dbf3c395.png)



# Gros électroménager 

## radiateur électrique

Sous tension, l'afficheur clignote et affiche 16.02. Le problème est connu. Résolu par le remplacement d'un condensateur 470 nF, écartement des pattes de 22,5 mm (ex : 0,47 µF Wima mkp x2 305V). 

![image](https://user-images.githubusercontent.com/90700891/229291440-84ec69dd-0644-4d4b-ba5a-de075d4b8e00.png)

un simple condensateur à l'intérieur du radiateur à changer et il remarche !

![image](https://user-images.githubusercontent.com/90700891/229291227-502d31bf-9b07-4b76-b59f-4e10f2475019.png)

Le condensateur (cercle rouge) est plus résistant (450 V) mais plus gros : il a été soudé sur l'autre face du contrôleur électronique


## Téléviseur

Un écran noir, un écran qui clignote ? c'est une panne fréquente ; l'allumage de l'écran a été réparé après démontage, vérification des tensions, nettoyage des connecteurs ... et il est reparti !

![image](https://user-images.githubusercontent.com/90700891/211190459-9aa3ceda-45ac-4d67-be19-3580373a665f.png)


vidéo ici https://user-images.githubusercontent.com/90700891/211190307-4c5a53ae-b291-470a-bbc1-5d39c8396f47.mp4


## Moteurs

 De nombreuses pannes sont souvent dues à de simples composants comme un condensateur de démarrage pour un moteur

![image](https://user-images.githubusercontent.com/90700891/206097985-46f4cb8c-18a6-4ac0-a2ad-a562ab60ab2c.png)

## micro onde

![image](https://user-images.githubusercontent.com/90700891/206099159-cc2facea-7a9c-402b-af17-3ff4133ffe48.png)

# Four encastrable

Comment réparer du gros électroménager ? le diagnostic est réalisé à distance ou sur place

https://www.repaircafe-orsay.org/reparer-un-four/

## Lave vaisselle

### Fuite de la cuve

le diagnostic de la panne a été fait à distance par echange de message ; j'ai retracé ci après la réparation : la panne a été trouvée avec une fuite de la cuve !

![image](https://github.com/arnaudrco/exemples/assets/90700891/c87b9023-d259-46b2-aa3e-3dfe9847ad2e)

chronologie et essais :

Il y a quelques jours, en plein lavage, le lave-vaisselle fait ce petit bruit de pompe continuel et ne finit pas son programme. On ouvre, la vaisselle est à peu près propre et le lave-vaisselle est vide d'eau, la vaisselle n'est pas tout à fait sèche.
On vide le lave-vaisselle, on essaie de le faire tourner à vide : il ne démarre pas le cycle de lavage.

Après quelques jours de vaisselle à la main, on profite du jour férié pour tenter autre chose !
- nettoyage du filtre d'arrivée d'eau, et on lance le lave-vaisselle en "prélavage" : le cycle ce fait normalement. Youpi ! On essaie de le faire tourner à vide : le cycle démarre, vidange initiale, admission d'eau, tourne normalement un moment, puis fait un petit bruit de pompe continuel et ne finit pas son programme. On ouvre, le lave-vaisselle est vide d'eau mais pas sec, le réservoir à lessive a été ouvert au cours du cycle.
- on lance un "prélavage" : pas d'admission d'eau... 
- on suit le mode d'emploi en cas de témoin "entrée/vidange" allumé : extraction et nettoyage du filtre d'arrivée d'eau, du clapet anti-retour de l'eau de vidange et on vérifie qu'il n'y a rien qui gène la rotation de la pompe de vidange.
- on sort le lave-vaisselle de son logement pour vérifier que les durites ne sont pas tordues.
- lave-vaisselle sorti et durite de vidange dans un seau : on met un peu d'eau dans le lave-vaisselle et on lance un "prélavage" : début de cycle semble normal, puis petit bruit de pompe continuel et ne finit pas son programme. On ouvre. Atmosphère chaude et humide, il y a eu de l'eau dans le lave-vaisselle. Le niveau d'eau au niveau de la pompe de vidange est au plus bas. Il y a de l'eau dans le seau.

Donc : admission d'eau un peu aléatoire. Vidange qui semble normale. Bruit de pompe qui ne s'arrête pas. Fin de cycle, en particulier séchage qui ne commence jamais. (il n'y a pas de séchage en mode prélavage, mais le cycle ne s'arrête pas). 

Programmateur encrassé qui n'arrive pas à passer à l'étape "fin de programme" ?
Pb de séchage en plus ? (ça, ça ne serait pas étonnant, ça fait un moment que le lave-vaisselle fait des glouglous au moment du séchage). Si c'est un pb de programmateur, comment ça se répare ?


Nouvel élément aujourd'hui : il y a manifestement de l'eau qui arrive dans le fond de la carcasse du lave-vaisselle (où elle ne devrait pas être : fuite intérieure...). Quand on vide cette eau en inclinant le lave-vaisselle vers le fond, ça démarre bien à tous les coups. Hypothèse : un capteur de fuite dans le  fond de la carcasse qui impose de vidanger, et qui fait vidanger tant qu'il y a de l'eau. Donc, demain après-midi après le Repair Café, démontage du fond du lave-vaisselle pour vérifier d'où peut venir toute cette eau ! Je ne manquerai pas, en plus, de vérifier si il n'y a pas un pb de pressostat à déboucher, au grand âge atteint par le lave-vaisselle, ce ne serait pas étonnant...

Le lave-vaisselle a l'air impeccable, pas une trace de calcaire à l'intérieur (sauf dans le fond de cuve et au niveau du flotteur qui fait contact quand il y a de l'eau). Une excellent candidat à la fuite : le joint de bas de porte, fendu... il n'y a plus qu'à trouver un remplaçant !
Je vais faire de la pub pour mon lave-vaisselle : après 15 ans de bons et loyaux services quotidiens, il réclame juste un nouveau joint de bas de porte pour repartir :-) par contre le joint de porte a l'air spécifique à la marque, et il a dû changer de forme pour les derniers nés, il ne va pas être complètement évident à trouver.

### débitmètre à nettoyer

![image](https://user-images.githubusercontent.com/90700891/226207181-30329919-b71c-480e-8183-fe75a0c21595.png)

Réalisée à l'aide de Thierry de Verrière le Buisson

- Du jour au lendemain, sans signe annonciateur, notre lave-vaisselle s'est mis à provoquer des coups de bélier, répétitifs, dans les canalisations d'eau et il n'atteint plus la phase de lavage (pastille non libérée).

- L'échange du débitmètre a permis de remédier à la panne du lave vaisselle (remplissage /vidange en continu sans lancement du programme).

- Le lave-vaisselle ne démarrait pas vraiment, bouclant sans fin sur <remplissage puis vidange partiel>. Après avoir cherché sur Internet, j'ai vu que la panne était probablement due à ce débimètre : le lave-vaisselle se remplit, mais ne détecte pas ce remplissage, jusqu'à ce que la sécurité de trop plein le fasse se vider (mais pas stopper le remplissage) donc ça boucle sans fin. Une fois remplacé le débimètre, tout est rentré dans l'ordre.

Après démontage, nettoyage des tuyaux et remontage, le lave vaisselle de Thierry est reparti !

https://www.repaircafe-orsay.org/des-reparations-faciles-et-rapides/

# Tutos sur internet

Les liens pour trouver des tutos [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs#tutos)

![image](https://github.com/arnaudrco/exemples/assets/90700891/3ecb0b29-be35-42df-97ef-4e77274aa4fe)

Vous en connaissez d’autres ? N’hésitez-pas à nous le faire savoir…


# Références

## Micro-onde

Fonctionnement-d-un-micro-onde sur https://academie-du-recyclage.fr/Fonctionnement-d-un-micro-onde

![image](https://github.com/arnaudrco/exemples/assets/90700891/df31b2f1-220d-4eb2-8eb6-b20cf1b2bf20)


Pas facile de réparer une panne mystérieuse tout seul ; au café, j'ai trouvé des conseils et l'intelligence collective aide beaucoup à mener l'enquête ; je recommande aussi aux réparateurs des références de livres comme [reparez-vous-meme-vos-appareils-electroniques](https://www.eyrolles.com/Informatique/Livre/reparez-vous-meme-vos-appareils-electroniques-9782212676211/) dans le wiki [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs#r%C3%A9f%C3%A9rences)


![image](https://github.com/arnaudrco/exemples/assets/90700891/e810c3c4-0c9d-4f1e-8aff-01cd15a8bfeb)

##  alimentation à découpage

![image](https://github.com/arnaudrco/exemples/assets/90700891/c8abbb42-e71f-41c1-9784-c07f622cba87)

Les vidéos de réparations que j'ai trouvées intéressantes (Gilles) ; elles sont vraiment savoureuses à écouter :

https://www.youtube.com/watch?v=1lnsS_6QuEc  (alim à découpage)

https://www.youtube.com/watch?v=JUtZB_2ljE0&list=RDCMUCVqmChrQTH3dvqqo9H3nhhA&index=4

Pages connexes :

* [ Réparer-un-micro-onde](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde)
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

liste des ateliers [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)