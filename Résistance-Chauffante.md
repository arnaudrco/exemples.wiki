8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# Résistance Chauffante

Merci à Dossonguy pour la rédaction et à José pour les ajouts 

Beaucoup de pannes sont dues aux 

<img width="360" height="333" alt="image" src="https://github.com/user-attachments/assets/aed121c3-c364-473d-bd66-79644dd38225" />

Qu'est-ce qu'une Résistance Chauffante ?
Une résistance chauffante, également appelée élément chauffant, est un composant électrique conçu pour convertir l'énergie électrique en énergie thermique (chaleur) par effet Joule.
    • Structure : Elle est généralement constituée d'un fil résistif (souvent un alliage de nickel-chrome) enroulé.
Selon le matériel concerné, elle peut être :
        ◦ A l’air libre, comme sur l’image précédente, 
        ◦ Insérée dans une gaine métallique isolée électriquement de ce fil par une poudre (comme de l'oxyde de magnésium), comme dans le cas de socles chauffants de bouilloires.
    • Fonctionnement (Effet Joule) : Lorsque le courant électrique traverse le fil résistif, ce dernier s'oppose à son passage (c'est la résistance électrique), ce qui a pour effet de le faire chauffer. La chaleur est ensuite transmise par conduction, convection ou rayonnement à l'environnement extérieur (air, eau, huile, etc.).

Comment Fonctionne le Test de la Résistance avec un Multimètre ?
Pour vérifier l’état de la résistance, un multimètre (en mode ohmmètre) permet deux tests essentiels : la continuité et l’isolation.
A. Test de Continuité (Pour vérifier si elle pourra chauffer)
Ce test vérifie si le circuit interne du fil résistif est d’un seul tenant complet (non coupé).
    1. Préparation :
        ◦ Sécurité : Déconnecter impérativement la résistance de toute source d'alimentation.
        ◦ Multimètre : Régler le multimètre sur le mode Ohmmètre (Ω), sur le calibre le plus bas (souvent 200 Ω).
    2. Mesure : Placer les pointes de touche du multimètre sur les deux bornes d'alimentation de la résistance (les cosses métalliques où les fils électriques se connectent).
    3. Interprétation des résultats :
    • Résistance Fonctionnelle : L'écran affiche une valeur en Ohms (généralement entre 10 Ω et 50 Ω, selon la puissance de l’appareil concerné). Cela indique que le fil résistif est intact et peut chauffer.
    • Résistance Défectueuse (Coupée) : L'écran affiche "1" ou "OL" (pour Over Limit / Surcharge ou Infini). Cela signifie que le fil résistif est coupé (circuit ouvert) et qu'elle ne chauffera plus.



Ici, notre résistance ne présente pas de défaut de continuité. Mais, pourtant, elle ne fonctionne pas. Pourquoi ? C’est l’importance du second test :

## B. Test d'Isolement (Pour vérifier si elle fait disjoncter)
Ce test vérifie l'absence de contact électrique entre le fil résistif et la masse métallique extérieure de la résistance. Un défaut d'isolement (ou mise à la terre/masse) signifie que le courant peut fuir vers la carcasse de l'appareil, ce qui fait généralement disjoncter l'installation électrique par le disjoncteur différentiel pour des raisons de sécurité.
    1. Préparation :
        ◦ Sécurité : Déconnecter impérativement la résistance de toute source d'alimentation.
        ◦ Multimètre : Régler le multimètre sur le mode Ohmmètre (Ω) ou sur le mode de test de continuité (souvent symbolisé par une icône de haut-parleur ou de diodes). Utiliser un calibre élevé (par exemple, 200M Ω (mega-Ohm) ou plus, si disponible, pour une meilleure évaluation de l'isolement, bien que le test de continuité suffise pour un diagnostic simple).
    2. Mesure :
        ◦ Placer une pointe de touche sur l'une des bornes d'alimentation de la résistance.
        ◦ Placer l'autre pointe de touche sur la masse métallique de la résistance (la gaine extérieure). 
    3. Interprétation des résultats :
        ◦ Résistance Fonctionnelle (Bon Isolement) : L'écran affiche "1", "OL" ou l'infini (∞) ; ou, en mode continuité, aucun signal sonore n'est émis. Cela signifie qu'il n'y a pas de continuité entre le fil chauffant et la masse ; l'isolement est bon (ou suffisamment haut).
        ◦ Résistance Défectueuse (Défaut d'Isolement) : L'écran affiche une valeur numérique (même faible, proche de 0 Ω) ou le multimètre émet un signal sonore (bip) en mode continuité.




On voit bien que notre test d’isolement nous donne une valeur numérique : notre résistance est donc défectueuse ! 

Pour finir, il est important d’adopter de bonnes mesures :

-Coupez TOUJOURS le courant : L'appareil doit être complètement débranché de toute source électrique au tableau général (disjoncteur sur OFF) avant de commencer. C'est la règle d'or de la sécurité électrique.
-Vérifiez l'Absence de Tension (VAT) : Utilisez le multimètre en mode Voltmètre V~ pour vous assurer qu'il y a 0 Volt aux bornes de la résistance avant de toucher aux fils ou aux bornes.
-Déconnectez la résistance : Retirez les fils de la résistance (phase, neutre et terre) pour l'isoler du circuit de l'appareil. Cela garantit que la mesure Ohmmètre (Ω) est précise et n'est pas faussée par d'autres composants.
-Utilisez le bon calibre Ohmmètre : Réglez le multimètre sur le calibre Ohms (Ω) approprié (souvent 200 Ω) pour la mesure de continuité, et sur un calibre élevé (M$\Omega$ ???? ou mode continuité/bip) pour le test d'isolement à la masse.
-Ne touchez pas les pointes de mesure : Lors de la mesure de la résistance (continuité), évitez de tenir les deux pointes de touche en même temps. La résistance de votre corps pourrait fausser le résultat.
-Nettoyez les bornes : Assurez-vous que les bornes de la résistance sont propres (non oxydées ou sales) pour garantir un bon contact électrique et une mesure fiable avec le multimètre.
-Interprétation correcte du défaut d'isolement : Le fait d'obtenir une valeur numérique (et non l'infini OL) lors du test entre une borne et la carcasse (la terre) signifie un défaut. Si ce défaut est confirmé, la résistance est dangereuse et doit être remplacée.

<img width="472" height="400" alt="image" src="https://github.com/user-attachments/assets/aa6826e6-5b03-4ce6-9131-f0cdb1000450" />

## B. Test d'Isolement (Pour vérifier si elle fait disjoncter)
Ce test vérifie l'absence de contact électrique entre le fil résistif et la masse métallique extérieure de la résistance. Un défaut d'isolement (ou mise à la terre/masse) signifie que le courant peut fuir vers la carcasse de l'appareil, ce qui fait généralement disjoncter l'installation électrique par le disjoncteur différentiel pour des raisons de sécurité.
    1. Préparation :
        ◦ Sécurité : Déconnecter impérativement la résistance de toute source d'alimentation.
        ◦ Multimètre : Régler le multimètre sur le mode Ohmmètre (Ω) ou sur le mode de test de continuité (souvent symbolisé par une icône de haut-parleur ou de diodes). Utiliser un calibre élevé (par exemple, 200M Omega ou plus, si disponible, pour une meilleure évaluation de l'isolement, bien que le test de continuité suffise pour un diagnostic simple).
    2. Mesure :
        ◦ Placer une pointe de touche sur l'une des bornes d'alimentation de la résistance.
        ◦ Placer l'autre pointe de touche sur la masse métallique de la résistance (la gaine extérieure). 
    3. Interprétation des résultats :
        ◦ Résistance Fonctionnelle (Bon Isolement) : L'écran affiche "1", "OL" ou l'infini (∞) ; ou, en mode continuité, aucun signal sonore n'est émis. Cela signifie qu'il n'y a pas de continuité entre le fil chauffant et la masse ; l'isolement est bon (ou suffisamment haut).
        ◦ Résistance Défectueuse (Défaut d'Isolement) : L'écran affiche une valeur numérique (même faible, proche de 0 Ω) ou le multimètre émet un signal sonore (bip) en mode continuité.




On voit bien que notre test d’isolement nous donne une valeur numérique : notre résistance est donc défectueuse ! 

Pour finir, il est important d’adopter de bonnes mesures :

-Coupez TOUJOURS le courant : L'appareil doit être complètement débranché de toute source électrique au tableau général (disjoncteur sur OFF) avant de commencer. C'est la règle d'or de la sécurité électrique.
-Vérifiez l'Absence de Tension (VAT) : Utilisez le multimètre en mode Voltmètre V~ pour vous assurer qu'il y a 0 Volt aux bornes de la résistance avant de toucher aux fils ou aux bornes.
-Déconnectez la résistance : Retirez les fils de la résistance (phase, neutre et terre) pour l'isoler du circuit de l'appareil. Cela garantit que la mesure Ohmmètre (Ω) est précise et n'est pas faussée par d'autres composants.
-Utilisez le bon calibre Ohmmètre : Réglez le multimètre sur le calibre Ohms (Ω) approprié (souvent 200 Ω) pour la mesure de continuité, et sur un calibre élevé (M mega ohm ou mode continuité/bip) pour le test d'isolement à la masse.
-Ne touchez pas les pointes de mesure : Lors de la mesure de la résistance (continuité), évitez de tenir les deux pointes de touche en même temps. La résistance de votre corps pourrait fausser le résultat.
-Nettoyez les bornes : Assurez-vous que les bornes de la résistance sont propres (non oxydées ou sales) pour garantir un bon contact électrique et une mesure fiable avec le multimètre.
-Interprétation correcte du défaut d'isolement : Le fait d'obtenir une valeur numérique (et non l'infini OL) lors du test entre une borne et la carcasse (la Terre) signifie un défaut. Si ce défaut est confirmé, la résistance est dangereuse et doit être remplacée.


<img width="466" height="520" alt="image" src="https://github.com/user-attachments/assets/fa5db6f5-83f9-4f78-80f1-629fbee589dd" />


1. [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
<img width="352" height="709" alt="image" src="https://github.com/user-attachments/assets/44bf0017-0261-4dd8-90bf-43080eb5af96" />

1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
* [ Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [ Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
* [ Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
* [ Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
