8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# [Test de performance](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle#test-de-performance)

les performances en calculs des processeurs varient de plus de 1 à 10 ; pour avoir un indice de plus de 50 000 : Pour un même processeur i5 : le PC qui a la meilleure carte graphique a la meilleure performance

<img width="379" height="437" alt="image" src="https://github.com/user-attachments/assets/e016fd97-1b18-4e89-a61f-7ef4b19ae84a" />

    https://browser.geekbench.com

<img width="413" height="43" alt="image" src="https://github.com/user-attachments/assets/9cee6496-465b-4483-849d-274dfee43aa3" />


# Recyclage disque dur

## sauvegarde

<img width="386" height="392" alt="image" src="https://github.com/user-attachments/assets/f54a4f97-4c08-4e08-85f6-af69b6cb53e8" />

que faire de disques durs anciens de serveur ? avec un simple boîtier cela fait une sauvegarde 

## stockage avec redondance

<img width="815" height="355" alt="image" src="https://github.com/user-attachments/assets/42c4f13f-db75-4d12-bce0-b8da4e29c1c5" />

En RAID 5 : (N - 1) x (taille du plus petit disque) : pour 3 disques de 3 To pour avoir 6  To fiabilisés

https://kb.synology.com/fr-fr/DSM/help/DSM/StorageManager/storage_pool_what_is_raid?version=7

# carte mère HS

L'ancienne carte mère était HS, tout le reste est de la récupération ; la nouvelle carte nage dans la grande tout PC, avec des connecteurs récents (HDMI, USB, audio..) et rapide : beau travail !

<img width="511" height="506" alt="image" src="https://github.com/user-attachments/assets/ef1d496a-0160-4ec4-a531-7107d1996ef3" /> 

https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme

# Recyclage Mac 

Comment installer Linux sur un Mac ? "Je n’ai jamais compris l’intérêt d’installer un autre système que macOS sur un MacBook?" me disait un bénévole ; c'est très utile si le système ne démarre plus

## Désactivez SecureBoot

Secure Boot, qui n’accepte par défaut que macOS ou Windows 10 via BootCamp, peut empêcher l'installation d'autres systèmes d'exploitation. Voici comment le désactiver :

    Allumez votre Mac et maintenez les touches Commande (⌘) + R jusqu'à voir le logo Apple.
    Dans le menu, sélectionnez Utilitaires > Utilitaire de Sécurité au Démarrage.
    Choisissez "Aucune sécurité" et authentifiez-vous en utilisant votre mot de passe macOS.

https://support.fleet.co/hc/fr/articles/5661642629277-Comment-installer-Linux-sur-un-Mac-Guide-complet-pour-remplacer-macOS-par-Ubuntu

# PC de compétition pour IA

Comment obtenir une bonne machine en recyclant du matériel ? Il faut beaucoup de mémoire ( même ancienne comme la DDR3) et une bonne carte graphique ( même ancienne comme une RX460 )

[Intelligence-artificielle](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle)

## carte graphique 

"big-gpus-dont-need-big-pcs" : la carte graphique influence les résultats ; le processeur est moins important : même un raspberry pi suffit 

<img width="407" height="408" alt="image" src="https://github.com/user-attachments/assets/a35119e1-161d-41b3-82c9-40f187785f07" />

si nous utilisons un Pi 5 par rapport à un serveur Intel

<img width="608" height="287" alt="image" src="https://github.com/user-attachments/assets/56b0b079-9148-4c54-93f5-a94daf3dc31a" />

une "vieille" carte RX460 donne déjà de bons résultats

<img width="595" height="327" alt="image" src="https://github.com/user-attachments/assets/73337049-087e-4138-b5fc-27d228a775d9" />

"big-gpus-dont-need-big-pcs" https://www.jeffgeerling.com/blog/2025/big-gpus-dont-need-big-pcs/

Arch Linux utilise des cartes "Turing" GTX  au moins 16xx ou RTX20xx  

# Réparation [ICI](https://github.com/arnaudrco/exemples/wiki/Tour-PC)

# PC pour association SNL

<img width="516" height="409" alt="image" src="https://github.com/user-attachments/assets/15ff20f4-85c3-4f9d-bdaf-d056bebdf43a" />

## PC anciens  (DDR2)

PC anciens équipés de mémoire DDR2. L'association HAIDF d'Orly a des PC (7 ou 8) tour à donner. Il s'agit de PC tournant sur des anciennes versions de  Windows (XP, Win8...) , prévues pour des simulateurs de vol, que l'on peut mettre à niveau ; nous les avons équipé de disque de 2 ou 3 To, sous Linux, avec 4 Go de RAM

## PC plus récents (DDR3)

PC équipés de DDR3 ; nous installons des logiciels plus gourmands en puissance de calcul de [saisie vocale](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC#saisie-vocale)

# [Carte mère à changer](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme) 

le PC est trop ancien ou la carte mère est abimée ; avec une carte mère avec accélération disque nvme, c'est un nouveau PC économique et puissant 

* kit 1 : carte mère NVME pour intel 2000 >> 3999
* kit 2 : avec processeur de serveur type XEON et mémoire DDR3 
* kit 3 : avec processeur XEON et mémoire DDR4

voir aussi :


* [Recyclage-PC](https://github.com/arnaudrco/exemples/wiki/Recyclage-PC)
* [PC-portable](https://github.com/arnaudrco/exemples/wiki/PC-portable)
* [NVME](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
* [réparation PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)