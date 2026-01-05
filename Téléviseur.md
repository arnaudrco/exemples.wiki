8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

Fiche de réparation établie par Michel

<img width="248" height="179" alt="image" src="https://github.com/user-attachments/assets/e883d481-9976-4a4a-a7a7-d038dba4d1f1" />

# [Réparations-circuits](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parations-circuits)

Pannes possibles sur un écran TV

#  rechercher le manuel de service

    https://www.manualslib.fr/manual
    
par exemple : avec "P2270HD Service Manual"
    https://www.manualslib.com/p/p2270hd+service+manual.html
    https://www.manualslib.com/manual/1397452/Samsung-P2270hd.html
    
    https://elektrotanya.com/

par exemple : avec "P2270HD"
    https://elektrotanya.com/showresult?what=P2270HD&kategoria=All&kat2=All
    Si on a la référence de la carte d'alim de la TV P2270HD, on a aussi son schéma. Ici, c'est BN44-00226C :
    https://elektrotanya.com/samsung_bn44-00226c_power_supply_sch.pdf/download.html


# le rétroéclairage : écran noir après un certain temps

    remplacement des LEDs
    https://www.youtube.com/watch?v=6k9eyhgfKuU
    https://www.youtube.com/watch?v=4fUs2XPQBUs

    recherche de défaut du rétroéclairage
    https://www.youtube.com/watch?v=fh91rcoAmHg

    CCFL, WLED, DLED, ELED, Mini LED, PWM
    CCFL : tubes de lampe fluorescente à cathode froide CCFL
    WLED : LED blanche → DLED et ELED
    ELED : LED éclairée par les bords
    DLED : LED à éclairage direct
    Mini LED : LED de 50 à 200 µm
    PWM : LED à modulation de largeur d'impulsion


#  les tensions, carte alimentation

    NB : s'il n'y a rien d'allumé, regardez du côté du fusible, du chargeur s'il y en a un, du primaire de la carte d'alimentation.

    forcer le démarrage d'une carte alimentation sur une tv samsung
    https://www.youtube.com/watch?v=MPBtgUC281A

    Les tensions générées par la carte d'alimentation de la TV sont souvent sérigraphiées sur la carte.

    Attention : En cas d'écran noir au démarrage mais avec une led d'état de repos/mise sous tension allumée, identifier si le problème provient des alimentations pour la carte Unité centrale (ex : 5v, 13v, ...) ou bien d'une absence de retro éclairage.
    Pour les TV disposant de rétro éclairage LED, la tension d'alimentation peut varier de 25 à 200v continus fonction du mode d'interconnexion des barres de led (parrallèle ou série). Pour les TV disposant de rétro éclairage à tubes
    la tension d'alimentation est alternative et de forte valeur (env 1000 V mais de faible courant ex : 8,2 mA). Attention les controleurs que nous utilisons pour sont limités en tension à ne pas dépasser (ex :1000 V continus et 750 V alternatifs).   

    cas du chargeur :
     la tension d'alimentation est alternative et de forte valeur (env 1000 V mais de faible courant ex : 8,2
     https://www.youtube.com/watch?v=_qMbOWSHFpM

    la carte d'alimentation, partie secondaire
    condensateurs bombés
    https://www.youtube.com/watch?v=ZItSUL_v0M8

    changement d'un CI
    https://www.youtube.com/watch?v=WrotwbobGfY

    défaut mosfet
    https://www.youtube.com/watch?v=Fh2huy7xyik

    résistance fusible et thermistance
    https://www.youtube.com/watch?v=k4GYE-R6_9Q


# l'eprom, carte-mère

    redémarrage en boucle
    https://www.youtube.com/watch?v=Sbys-jjbWYg


#  trait vertical

    mauvais contact
    https://www.youtube.com/watch?v=InCHYFNBa5w

    défaut bandeau LEDs
    tensions possibles par LEDS : 3 V, 6 V ou 9 V
    https://www.youtube.com/watch?v=JCK3SdvDz7I&t=44s
    
    test
    https://www.youtube.com/watch?v=79zieFoK0gk

    défaut fil alimentation d'un bandeau
    https://www.youtube.com/watch?v=bfcn8mroehk

#  la dalle

    démonter la dalle et la changer
    https://www.youtube.com/watch?v=4dsVqWcQK4Q
    https://www.youtube.com/watch?v=xs4GsT6xx8g

    une réparation rigolote :-)
    https://www.youtube.com/watch?v=pCYl3HZKn3w

    avec des rayures
    https://www.youtube.com/watch?v=nxbBPxnM_ys






