8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# Sauvegarde des NVME

Panne de PC ? De nombreux portables ont maintenant des disques miniatures de nouvelle génération dit NVME ; pour sauvegarder les données j'utilise souvant un boîtier de disque dur "M.2" de disque dur externe avec une interface USB C, prise en charge du protocole SATA et NVME

<img width="370" height="303" alt="image" src="https://github.com/user-attachments/assets/c29d6255-3b78-4459-8b7f-249eaf61f0a1" />


# Faire du neuf avec de l'ancien 

Comment restaurer des vieilles tours PC ? lorsque le boîtier est au format ATX et que l'alimentation est suffisamment récente, j'ai testé l'installation d'une carte mère PC avec accélération NVMe (Non volatile Memory Express) des accès disques


Témoignage de Jérôme :

"Maintenant on a des tonnes de cartes mères qui pourrissent dans nos caves ou même dans la rue. Des vieux pc qui partent à la déchetterie, pourquoi acheter du neuf? si ce n’est pour le plaisir que ça ailles un peu plus vite. Mais comme on met des softs encore beaucoup plus gros dessus, le gain n’est pas toujours probant.

Dans mon bureau , j’avais retrouvé un vieux vieux PC de 1999, avec windows 2000 je crois. Je l’allume, je clique sur word et Excel, et ça s’ouvre instantanément. Quelle ne fût pas ma surprise… Enfin ça m’a rappelé ce que je connaissais début des années 2000 avec mon PC à base de pentium 2 je crois.

Qu’a t-on gagné depuis ?

C’est peut-être un peu plus joli, mais cette débauche d’effets graphiques -que j’aime bien- mais cela a un coût, en terme de vitesse d’exécution, d’obsolescence programmée ou en tous cas prévisible, et en termes écologiques aussi.

J’aime la technologie, mais je suis de plus en plus écœuré par la débauche de moyens dans laquelle on nous emmène, un peu comme comme quand on est addict au sucre (j’aime bien les pâtisseries) et qu’on a envie d’en manger de plus en plus, jusqu’à être malade..."

Avez-vous besoin d'un PC puissant ? Samuel cherche des petits PC pour apprendre l'informatique système : un simple [Raspberry-Pi](https://github.com/anumby-source/jouets/wiki/Raspberry-Pi) fait plein de choses pour s'initier à l'informatique et un pico 
[Raspberry-Pico](https://github.com/anumby-source/raspberry-pico/wiki) peut faire tourner  [rust](https://github.com/anumby-source/jouets/wiki/Rust)


#  kits pour vieux PC 

Dommage d'avoir des vieux PC abandonnés parce qu'ils sont devenus trop lents ou vulnérables. Avec un vieux boîtier, des mémoires et un processeur d'occasion il suffit d'une nouvelle carte mère. J'ai choisi un modèle à 20€ qui a même l'accélération par un petit disque relié directement sur la carte ( NMVe )

![image](https://github.com/arnaudrco/exemples/assets/90700891/2d909506-be53-41a2-a20d-8fc5108beae6)

J'ai préparé 3 kits

* kit 1 : carte mère pour intel 2000 >> 3999
* kit 2 : avec processeur de serveur type XEON et mémoire DDR3 
* kit 3 : avec processeur XEON et mémoire DDR4

Pour un Intel XEON, j'ai monté une carte graphique supplémentaire

![image](https://github.com/arnaudrco/exemples/assets/90700891/8afe5f75-f572-489b-ab65-002673ef0b24)

les brokers vendent des processeurs d'occasion très économiques , et les NVMe sont une façon de faire des évolutions plus tard avec un accès rapide à des pages pour épauler un gros disque recyclé : le kit 3 donne accès à 90% des derniers jeux de la boutique des applications

Voici l'intérieur du kit 3 avec la carte RX 580 montée

![image](https://github.com/arnaudrco/exemples/assets/90700891/bf16a87a-b3f3-4d8a-b3b7-c10a93a5befc)


# montage du PC

Cela n'a pas été immédiat. J'ai testé l'accélération NMVe en vérifiant sa présence avec une commande ls (liste) particulière lsblk : La commande lsblk permet d'obtenir la liste et les caractéristiques des disques et de leurs partitions ; le PC est fonctionnel !

![image](https://github.com/arnaudrco/exemples/assets/90700891/77b8d4d2-e6ef-46e6-912c-b72d52cf0695)

Suivant les installations, il faut lancer nvme-drive-auto-installer.sh Pour un Linux récent ( testé avec Mint 21 ) tout était fait !

https://gist.github.com/justsml/6e1f69b3e3afa5a10455438dd7322e66

voici les résultats du NVMe ( 256 Go ) : 

![image](https://github.com/arnaudrco/exemples/assets/90700891/b636f1ad-d2cb-4323-bbab-dceaf5a9a92f)

# références

## install party

https://academie-du-recyclage.fr/Installer-Debian

## NVMe du neuf avec de l'ancien

![image](https://github.com/arnaudrco/exemples/assets/90700891/1c4def7e-0baf-4860-a5ac-323f672af5d4)

"Le protocole NVMe devient la norme de communication entre une machine et ses disques SSD. Il permet aux SSD d’être bien plus performants que lorsqu’ils sont reliés sur leur connecteur série (SATA)". On retourne après quelques années de promotion de l'interface série à une interface parallèle. Commentaire de Patrick de Viroflay : Encore un peu et l'on va revenir à du 8 bits parallèles (l'IDE) ! comme la mode, un éternel recommencement ?

https://www.lemagit.fr/conseil/Pourquoi-les-SSD-NVMe-sont-ils-plus-performants

## un ordinateur dans un bidon


![image](https://github.com/arnaudrco/exemples/assets/90700891/9417959f-1758-4564-a098-0e716ed94d7e)

PrimTux une distribution à but éducatif

https://www.framboise314.fr/primtux-sur-raspberry-pi-une-distribution-educative-de-3-a-10-ans/#Lrsquoadaptation_de_PrimTux_sur_Raspberry_Pi


A lire aussi

* [Raspberry-Pi](https://github.com/anumby-source/jouets/wiki/Raspberry-Pi)
* [Raspberry-Pico](https://github.com/anumby-source/raspberry-pico/wiki)
* [Rust sur pico](https://github.com/anumby-source/jouets/wiki/Rust)
* [Tour-PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
* [ Réparation de smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)

Les autres ateliers du Proto 204 [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)