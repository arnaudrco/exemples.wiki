8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

vivre sans Google et Gmail ? C'est possible ! Michel le recommande même

# pilote manquant

C'est la tuile : la carte WIFI est vue comme une clé USB sous linux  ; très souvent Linux trouve tout seul les pilotes ; merci à Jean-Pierre pour son aide pour ma clé 

<img width="336" height="321" alt="image" src="https://github.com/user-attachments/assets/70283934-123a-4a09-b718-892454611880" />

commentaire de JP : le dongle n’est pas encore en mode Wi-Fi, il se présente comme une petite clé USB contenant les drivers Windows . "lsusb" donne une liste contenant : ID a69c:5721 aicsemi Aic MSC qui est notre nouvelle clé

    lsusb

<img width="604" height="172" alt="image" src="https://github.com/user-attachments/assets/78c01fa0-aa78-4fd2-bda6-6f616a5cd48c" />

Il faut basculer du mode disque au mode Wifi ; rentrer la commande "usb_modeswitch"

    sudo usb_modeswitch -v a69c -p 5721 -K

<img width="605" height="167" alt="image" src="https://github.com/user-attachments/assets/16361efa-68a0-4e30-96c0-a6a32d573203" />

PB Driver pas dans le noyau linux , il faut l'installer à part

### Installation du pilote 

Le pilote est récupéré suivant l'adresse donnée dans l'AUR ArchLinux de [aic8800-dkms-git](https://aur.archlinux.org/pkgbase/aic8800-dkms-git)

    sudo apt update
    sudo apt install git dkms build-essential linux-headers-$(uname -r)
    git clone https://github.com/a5a5aa555oo/aic8800
    cd aic8800`
    make
    make install

Puis installer le driver dans linux  : modprobe  aic8800_fdrv

le driver doit être installé : on le vérifie en faisant  un `lsmod |grep aic` ou `ip a` (on doit voir une nouvelle carte wifi )  `dmesg |grep -i aic`

On peut alors se connecter en wifi comme d'habitude

Rendre cela permanent

    sudo nano /etc/udev/rules.d/aic8800.rules

- Mettre la ligne  : `ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="a69c", ATTR{idProduct}=="5721", RUN+="/usr/sbin/usb_modeswitch -K -v a69c -p 5721`
- reboot

La clé ne doit plus apparaître comme un periph de stockage au démarrage : un `lsusb`  donne : ID a69c:88dc AIRSemi AIC8800DC. Linux doit avoir chargé les driver AIC `lsmod |grep aic`. Ouf !

<img width="501" height="68" alt="image" src="https://github.com/user-attachments/assets/2a8b4409-9165-4cf2-bcbd-9dbd08dc9aa1" />


# Regarder la TV en différé

Regarder les emissions hors direct avec Captv ; la version linux est encore en version béta ; extraire de dossier captvty-3.xxx

<img width="1033" height="516" alt="image" src="https://github.com/user-attachments/assets/ecf22f7a-0447-4fe7-ba1c-acce12f61daa" />

la version windows a été complétée par une version linux ; pour la lancer installer "mono" et lancer dans le dossier

     sudo apt install mono-complete 
     mono Captvty.exe Pacman gére les dépots avec une très grande bibliothèque d'utilisateurs AUR (Arch User Repositories) et une bonne documentation Wiki

https://v3.captvty.fr/linux

# Linux

"Savez-vous s’il existe, près d’Orsay, des ateliers ou des temps collectifs pour accompagner ceux qui veulent se lancer dans les logiciels libres, comme Linux ? Est-ce que vous en organisez-vous vous-même, ou pourriez en organiser ? Je recherche un peu d’aide pour moi, et éventuellement pour d’autres personnes intéressées, mais je ne trouve rien dans les environs d’Orsay."

Venez nous voir salle des Muses ! Nous avons des ateliers le mercredi après midi hors vacances scolaires

# saisie vocale 

<img width="383" height="132" alt="image" src="https://github.com/user-attachments/assets/589fb31a-c16e-4161-882c-314c3b594b4f" />

## test sur journal TV

Merci à Jean Pierre pour son essai ; il faut beaucoup de mémoire pour le modèle large ; les résultats sont excellents

Whisper.cpp-git : Début du journal d'Arte

1er essai modele ggml-tiny.bin : temps de traitement 1mn 44s 

[00:00:00.000 --> 00:00:10.000]   (musique)
[00:00:10.000 --> 00:00:15.000]   Gauton Abenbe Bienvenue dans cette nouvelle édition dominée par l'extension du conflit au moyen de rien.
[00:00:15.000 --> 00:00:19.000]   Au sommaire Donald Trump, près envoyé des troupos sols en iranfiné Césaire,
[00:00:19.000 --> 00:00:29.000]   les frappes et frappes rèlées au américaine se poursuivent, terrennt ripostes en visant l'État et breux et les pays du Golf et à deuxième fron, c'est ouvert au Liban.

2ème essai modele ggml-tiny.bin : temps de traitement 1mn 44s -> reproductible  

3ème essai modele ggml-base.bin : temps de traitement  3mn 06s
[00:00:00.000 --> 00:00:06.040]   Gouttenabon, bienvenue dans cette nouvelle édition dominée par l'extension du conflit au Moyen-Orient.
[00:00:06.040 --> 00:00:13.360]   Au sommaire Donald Trump pré-envoyé des troupes au sol en Iran, c'est nécessaire. Les frappisseraient éleaux américaines se poursuivent.
[00:00:13.360 --> 00:00:27.680]   Térant, riposte en visant l'État ébreu et les pays du golf, il y a un deuxième fronc est ouvert au Liban.
[00:00:27.680 --> 00:00:38.200]   Une européenisation de la dissuasion nucléaire est plus d'ogives, c'est ce qu'annoncez manuel Macron, face aux nouvelles menaces et aux désengagement américains.

4ème essai modèle ggml-large-v3.bin : temps de traitement  1h39mn mais 1G de swap
[00:00:00.000 --> 00:00:00.120]   ...
[00:00:00.120 --> 00:00:14.800]   Guten Abend, bienvenue dans cette nouvelle édition dominée par l'extension du conflit au Moyen-Orient.
[00:00:14.800 --> 00:00:18.980]   Au sommaire, Donald Trump prêt à envoyer des troupes au sol en Iran si nécessaire.
[00:00:18.980 --> 00:00:22.420]   Les frappes israélo-américaines se poursuivent.
[00:00:22.420 --> 00:00:26.040]   Téhéran riposte en visant l'État hébreu et les pays du Golfe.
.

Les anciennes applications sont maintenant dépassée. L'installation d'un outil gratuit est un peu compliqué. La saisie vocale automatique a fait des progrès avec AI depuis textfromtospeech

www.textfromtospeech.com/fr/voice-to-text/

<img width="692" height="318" alt="image" src="https://github.com/user-attachments/assets/b072743d-b14d-46df-9dfa-6f306104f557" />

En cours de construction ; j'avais IBM Viavoice et Dragon en version commerciale ; il existe des équivalents : openAI a entraîné un réseau de neurones artificiels, Whisper sous licence open-source. L'installation sous Linux est lourde ; il utilise les ressources "NIVIDIA" des cartes graphique ( non testé ) ; avec un gros disque et une bonne carte graphique c'est amusant de monter "whisper" pour parler dans toutes les langues !

https://github.com/openai/whisper

Jean Pierre a récupéré un  des PC des simulateurs de vol :en ajoutant un gros disque et de la mémoire nous avons le projet d'installer le logiciel libre WHISPER avec une traduction automatique vocale vers texte dans toutes les langues des réfugiés venant à SNL aux permanences !

https://github.com/franckferman/Whisper_Transcriber

## en ligne

adresse
    
    https://console.deepgram.com/

choisir l'application speech to text

<img width="1155" height="485" alt="image" src="https://github.com/user-attachments/assets/4790b5ca-c815-4653-b0e6-ab96778df36e" />


"test pour" ; la transcription est rapide

<img width="586" height="431" alt="image" src="https://github.com/user-attachments/assets/086bb75a-1192-468d-a0fa-3971ef356e9c" />


pas simple ; il faut s'enregistrer pour avoir une clé OPEN AI ; très efficace


## hors ligne 

le PC doit avoir de la mémoire

<img width="889" height="261" alt="image" src="https://github.com/user-attachments/assets/2b6a3f1e-1490-4a04-8950-a8bfef48494b" />


une chaine à installer

<img width="663" height="308" alt="image" src="https://github.com/user-attachments/assets/b5bce754-1936-4c5a-b7d7-994894e42474" />

le mode d'emplie de stephane-robert utilise la commande

    curl -fsSL https://ollama.com/install.sh | sh

https://blog.stephane-robert.info/docs/developper/programmation/python/ollama/


## Whisper sous Arch Linux

<img width="335" height="180" alt="image" src="https://github.com/user-attachments/assets/b600f24b-e3c4-4deb-b2a6-c23a90a7c3cc" />

Plus difficile que les autres Linux mais Archlinux est une version très stable ; c'est une autre façon d'installer la reconnaissance vocale

<img width="491" height="306" alt="image" src="https://github.com/user-attachments/assets/9360a167-4220-473e-bc99-5fcf5ec5ee95" />

### une riche bibliothèque

Pacman gère les dépôts avec une très grande bibliothèque d'utilisateurs AUR (Arch User Repositories) et une bonne documentation Wiki

yay -S paquet yet another installer


    https://aur.archlinux.org/packages/whisper.cpp-git

pour Whispper 

https://aur.archlinux.org/packages/whisper.cpp-model-large-v3-q5_0

## microphone

Un bon microphone est indispensable pour la reconnaissance ; code [microphone](https://github.com/anumby-source/jouets/wiki/microphone-MEMS) pour s'amuser à construire une liaison HIFI !


## Speech note

<img width="377" height="285" alt="image" src="https://github.com/user-attachments/assets/94aa3582-3bc6-4dea-8d6c-e8de0fdb9a46" />

    flatpak install flathub net.mkiol.SpeechNote

## dictée vocale via une application 

source https://doc.ubuntu-fr.org/reconnaissance_vocale

[Speech Note](https://flathub.org/apps/net.mkiol.SpeechNote), est une application qui permet de convertir ce que vous dictez en texte. Elle est présente dans les dépôts sous forme de [Flatpak](https://doc.ubuntu-fr.org/flatpak), vous pouvez l'installer via [logiciel](https://doc.ubuntu-fr.org/gnome-software).
    X voice : utilise une librairie ViaVoice d'IBM qui est payante.
    [Dragon Naturally Speaking](https://en.wikipedia.org/wiki/Dragon_NaturallySpeaking) : fonctionne [moyennement](http://appdb.winehq.org/appview.php?versionId=3227) sous Wine, il permet de dicter dans NotePad par exemple. Il peut aussi être utilisé grâce à l'interface [Platypus](http://thenerdshow.com/platypus.html).
    [FreeSpeech](https://www.thenerdshow.com/freespeech.html) utilise les librairies [pocketsphinx](https://doc.ubuntu-fr.org/pocketsphinx).
    [VOSK](https://alphacephei.com/vosk/) : [mode d'emploi pour transcrire un fichier audio](https://forge.chapril.org/tykayn/transcription) par Tykayn
    [LinSTT](https://doc.linto.ai/#/services/linstt) : service Speech-To-Text de l'assistant vocal LinTO
    [Handy](https://handy.computer/) est une application disponible en [appimage](https://doc.ubuntu-fr.org/appimage) multiplateforme qui utilise les bibliothèque Parakeet où Whisper .

# Logiciel de navigation BRAVE

<img width="297" height="134" alt="image" src="https://github.com/user-attachments/assets/6e9352ca-9e3d-4152-957d-02b651363218" />

il existait une [radio numérique ](https://github.com/anumby-source/jouets/wiki/Radio-num%C3%A9rique) sous Chrome réalisée par un développeur indépendant ; arretee depuis 2025 ;passez à Brave moins intrusif que Google Chrome

<img width="713" height="214" alt="image" src="https://github.com/user-attachments/assets/283f7222-543c-4437-b8f6-59afcdeb7909" />


# Disques frauduleux

Malheureusement, des visiteurs arrivent avec des disques ou des clés USB qui "ne marchent pas"

<img width="405" height="159" alt="image" src="https://github.com/user-attachments/assets/4e837c47-8db1-4c97-9dab-726f4d6316b5" />

Un disque est vendu pour 2To (2000 Go)  ; il en contient en fait seulement 62 ; le test est facile à faire [test](https://www.grc.com/validrive.htm)

<img width="409" height="328" alt="image" src="https://github.com/user-attachments/assets/efba1c2a-c0cf-409d-8100-2435ae846f59" />



# disque portable Windows "exFAT"

J'ai failli jeter un disque en voulant le formater. Certains disques amovibles ne fonctionnent pas tout de suite sous Linux ; il faut installer un pilote pour le vieux format de Windows (exFAT) ; depuis 2025 Linux Ubuntu et ses dérivés le prend en charge de façon native.  

<img width="390" height="259" alt="image" src="https://github.com/user-attachments/assets/8c3c0d32-c5ee-4045-95ef-1cc95a9efa61" />

Le format exFat (Extended File Allocation Table) est reconnu sous Linux avec "exfatprogs"

    sudo apt install exfatprogs

Il existe de nombreux tutos expliquant le montage

## [formater_une_partition_en_exfat](https://doc.ubuntu-fr.org/exfat#formater_une_partition_en_exfat)
 
exFAT est toutefois plus limité, moins fiable, moins performant et moins sécurisé que les systèmes de fichiers UNIX, tels que [ext4](https://doc.ubuntu-fr.org/ext4) et [Btrfs](https://doc.ubuntu-fr.org/btrfs), privilégiés sur Linux (lui-même étant basé sur UNIX) :

    il ne gère pas de droit d'accès par utilisateur (les fichiers sont accessibles à toute personne ayant accès au support)
    il ne peut pas être redimensionné
    il n'accepte pas les caractères spéciaux dans les noms de fichiers ou de répertoires
    il ne distingue pas majuscules et minuscules dans les noms de fichiers ou de répertoires
    il n'implémente pas de journalisation (il est donc moins fiable car moins tolérant aux incidents et aux coupures intempestives)
    il ne propose pas de chiffrement
    il ne défragmente pas à la volée, et peut finir après de nombreux cycles écriture / effacement par être très fragmenté, ce qui réduit les vitesses d'accès sur les disques durs mais n'a pas d'incidence sur la mémoire flash.

Jusqu'au 27 août 2019, exFAT était la propriété de Microsoft qui percevait des royalties lors de son implémentation. Microsoft a ensuite transféré la propriété de ses brevets à [Open invention network](https://fr.wikipedia.org/wiki/Open%20invention%20network) qui en a libéré l'utilisation. L'implémentation Linux est donc désormais libre.

# Jeux sous Linux

[90%-des-jeux-windows-sont-desormais-compatibles-avec-linux](https://www.lesnumeriques.com/appli-logiciel/nouveau-record-90-des-jeux-windows-sont-desormais-compatibles-avec-linux-n244532.html)

"Le jeu sous Linux franchit une nouvelle étape. Une analyse récente basée sur les rapports de compatibilité de ProtonDB (la base de données communautaire de Valve) confirme que la compatibilité des jeux Windows sur le système d'exploitation libre n'a jamais été aussi élevée."

# Appareils débridés

[open-printer-imprimante-raspberry-pi-sans-drm](https://korben.info/open-printer-imprimante-raspberry-pi-sans-drm.html)

<img width="1181" height="388" alt="image" src="https://github.com/user-attachments/assets/a2fe1768-541a-4e93-b5f7-2d68772f281d" />

Découvrez avec [Ambroise](https://www.reppersdelight.spacymen.com/index.php?category/Weedo) comment ressusciter une vielle [Imprimante-3D-jouet-TINA2](https://github.com/arnaudrco/festisol/wiki/Imprimante-3D-jouet-TINA2)





# Impression 3D

C'est rageant d'avoir une idée de pièce à fabriquer et de ne pas savoir comment faire. L'impression 3D devient de plus en plus un service facilement accessible ; j'ai trouvé de multiples outils libres pour l'utiliser

<img width="606" height="306" alt="image" src="https://github.com/user-attachments/assets/6fd63939-741e-4b6f-b637-fb6fb27f886e" />

https://github.com/arnaudrco/exemples/wiki/Impression-3D

https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D

J'utilise [CURA](https://ultimaker.com/fr/software/ultimaker-cura/) pour "trancher". Le logiciel remplit progressivement les formes à creer. C'est impressionnant de voir fonctionner l'imprimante avec les instructions "gcode" pour guider la buse d'impression

<img width="344" height="301" alt="image" src="https://github.com/user-attachments/assets/5e1d0197-2e07-49ae-8b63-081701a9dc97" />


A lire un modeleur pour programmer avec [Openscad](https://github.com/arnaudrco/exemples/wiki/Impression-3D-Openscad) ou une variante de scratch [Codeblock](https://www.tinkercad.com/codeblocks)



<img width="600" height="340" alt="image" src="https://github.com/user-attachments/assets/c8a06fd3-5d8b-4cc5-a0d3-d366d8c5fe4a" />

# Kit de demarrage LINUX

<img width="366" height="415" alt="image" src="https://github.com/user-attachments/assets/ea0a626a-1039-45a1-bf35-d3b8a36efb55" />

[kit-de-demarrage-pour-creer-votre-propre-repair-cafe-linux](https://www.repaircafe.org/fr/bientot-disponible-le-kit-de-demarrage-pour-creer-votre-propre-repair-cafe-linux/)




# Passage à Linux 

Est-ce que je peux facilement transformer mon portable PC, ma tablette ou mon téléphone sous Linux ? A la base Android est construit à partir de Linux. J'utilise pour les systèmes linux les listes de matériels compatibles

Commentaire de Fred : Pour la tablette, j'ai installé ubuntu classique (gnome) sur une tablette thomson, et moi qui déteste l'interface ubuntu, là j'ai grandement apprécié gnome. Trop bien pour une tablette. C'est christophe qui l'a maintenant. Difficulté pour accéder au bios, mais ensuite ca a été après plusieurs essais pour démarrer ubuntu de la clé. Installation sans difficulté

Testez les distributions Linux en ligne sur https://distrosea.com/fr/

<img width="1031" height="409" alt="image" src="https://github.com/user-attachments/assets/60e54d2f-eada-45ca-93fb-139e2bee98ea" />

11.6% de Linux en France ! Pas mal et d'autant plus étonnant que l'on ne trouve pas beaucoup d'ordinateur équipé de Linux à l'achat. Pour SNL Orsay avec un accompagnement tous les PC donnés sont linux et le retour de panne est très faible https://gs.statcounter.com/os-market-share/desktop/france

<img width="1280" height="720" alt="StatCounter-os_combined-FR-monthly-202408-202508" src="https://github.com/user-attachments/assets/420721c2-6336-400f-aeb6-7c085f35d21a" />


## Matériels compatibles

Le choix est vaste. liste accessible lineageos ici https://wiki.lineageos.org/devices/

<img width="912" height="279" alt="image" src="https://github.com/user-attachments/assets/2ee9e528-bf7c-4757-88bf-eb0bce90bbf6" />

Michel m'a fourni de nombreuses références 

<img width="356" height="276" alt="image" src="https://github.com/user-attachments/assets/571c3db0-3111-41ea-8110-ea44064d7109" />


https://e.foundation/get-e-os/ 

<img width="534" height="332" alt="image" src="https://github.com/user-attachments/assets/872b47c5-b5e5-43e8-9a3e-2a400ac3d8f8" />

https://postmarketos.org/ 

Libérer son portable pour passer à une version Linux Ubuntu https://ubports.com/

<img width="580" height="424" alt="image" src="https://github.com/user-attachments/assets/b9ca2fc6-4a38-4d57-9e76-66383418b235" />

## Installation Linux à la fin du support W10

<img width="595" height="314" alt="image" src="https://github.com/user-attachments/assets/506f7d9c-6e97-4cf8-a853-f1cb0f0ab3a7" />

https://endof10.org/

La campagne installation Linux a pour but de recenser les lieux où il est possible pour le public de migrer vers Linux, à l'occasion de la fin du support de Windows 10.

# Mémoire RAM

Une mémoire défaillante soudée sur un ordinateur portable ; impossible à réparer ? MEMTEST86 a permis de sauver cette machine !

<img width="910" height="368" alt="image" src="https://github.com/user-attachments/assets/d536dbab-ec91-4414-8375-45818579f756" />

Commentaire de Fred : Quel dépannage ! Bravissimo ! Et documentation toujours aussi belle 

Merci Michel pour cette documentation pour réparer des mémoires RAM défaillantes

https://github.com/arnaudrco/exemples/blob/main/2025-07-16_PC%20%E2%80%93%20Probl%C3%A8mes%20RAM.pdf

# Cloud et [IA](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle#data-center) 

Dimanche soir le directeur de BPI notait : "la bataille du cloud est perdue pour l'Europe". Guillaume Poupard « Si on considère que la bataille du Cloud est perdue en Europe , cela veut dire que l'on perd également celle de l'intelligence artificielle"

## références
Dimanche 26 janvier dans l’émission C politique, Nicolas DUFOURCQ Directeur général de Bpifrance, auteur de « La Désindustrialisation de la France » 

Post de Guillaume Poupard : https://fr.linkedin.com/posts/guillaume-poupard-3604531b5_donn%C3%A9es-de-sant%C3%A9-des-fran%C3%A7ais-lh%C3%A9bergement-activity-7161398415174615041-Haqo

merci pour les vidéos viméo .. sans pub : on peut se préserver des espaces de liberté  en s'adaptant en changeant google contre qwant , linux plutôt que microsoft, ou les outils libres que la suite 365 qui vient d'augmenter de 30% cette année

Lire aussi rapport SHIFT [Data Center](https://github.com/arnaudrco/exemples/wiki/Intelligence-artificielle#data-center)

# Logiciels libres PC

"rendez vous compte on nous oblige a prendre des logiciels gratuits"  expliquait sur france culture Ludovic Friat, vice-président du tribunal judiciaire de Bobigny et secrétaire général de l’Union Syndicale des magistrats (USM)

Nous recommandons la lecture de https://www.april.org/

# navigateur

![image](https://github.com/arnaudrco/exemples/assets/90700891/97201a1d-aec2-44a8-b4ca-280b7e91ed69)

Les administrations ne laissent pas toujours le choix. Le navigateur Firefox est excellent ; si vous devez utiliser chromium suivez [how-to-install-chromium-browser-on-linux-mint](https://www.linuxcapable.com/how-to-install-chromium-browser-on-linux-mint/)

    sudo apt install chromium-browser -y

# Musique

[sonic-pi](https://github.com/anumby-source/jouets/wiki/Musique#logiciel-sonic-pi) pour programmer le Bolero sous forme [Mathématique](https://github.com/anumby-source/jouets/wiki/Math#musique)

![image](https://github.com/arnaudrco/exemples/assets/90700891/dab6592b-70b5-419f-8427-7600aea1eecd)

# Enlever les mots de passe admin Windows

Créer une clé Medicat sur https://lecrabeinfo.net/telecharger/medicat-usb-avec-mini-windows-10

Je l'utilise pour enlever les mots de passe admin Windows

il faut pouvoir démarrer sur la clé,  donc potentiellement accéder aux réglages du bios 

# Disques ou cartes SD abimés

des documents perdus sur un disque ou un carte mémoire ? la récupération est longue mais plusieurs outils sont très pratiques comme PC Inspector File Recovery [ici](https://github.com/arnaudrco/exemples/tree/main/PC%20Inspector%20File%20Recovery)

![image](https://user-images.githubusercontent.com/90700891/213652766-f6433541-d70f-45f9-bf9f-39edbe18fcfb.png)

sélectionnez le disque abimé et lancer la sauvergarde

![image](https://user-images.githubusercontent.com/90700891/213654358-8c97c995-147a-42e2-94e7-47afdfd59b1e.png)



# [PlatformIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Platformio)


# arduino

Pour enregistrer des cartes supplémentaires

![image](https://user-images.githubusercontent.com/90700891/210373856-5871c11d-c342-4feb-8249-fd2c00d9baab.png)


     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
     http://arduino.esp8266.com/stable/package_esp8266com_index.json
     https://raw.githubusercontent.com/dbuezas/lgt8fx/master/package_lgt8fx_index.json
     http://digistump.com/package_digistump_index.json
     http://dl.sipeed.com/MAIX/Maixduino/package_Maixduino_k210_dl_cdn_index.json

Une boite à outils avec de gauche à droite plusieurs calculateurs arduino (8/16 MHz) esp8266 (80/160 MHz) esp32 (2x200 MHz) prototypes ou intégrés Modules M5

![image](https://user-images.githubusercontent.com/90700891/204379242-efb52ce2-f66b-4090-835f-33b2a4a42583.png)

Nous utilisons les bibliothèques bien fournies disponibles pour arduino

![image](https://user-images.githubusercontent.com/90700891/204380058-4a6473fa-a40f-4255-980e-1528fffca08b.png)

mesure de courant INA 219

centrales inertielles MPU 9250

radar HB 100

capteur de couleur "caméléon"

horloge RTC DS 1307 

Afficheur grand format MAX 7219

Afficheur LCD 1602

Sapin de Noel (NeoPixel)

Servo moteur

Détecteur gestuel 9960 …


https://github.com/anumby-source/jouets/wiki

# [montage vidéo](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)

avec un logiciel de gravure DVD sous Linux comme Brasero en déposant les fichiers  sur le répertoire DVD

![image](https://user-images.githubusercontent.com/90700891/203563486-6a13896b-3d98-4516-afe2-1fc3d9af2dac.png)

des montages créés pour l'association  :

https://github.com/arnaudrco/visio/wiki/Video

Pour ajouter des effets comme au cinéma, ShotCut est complexe  des initiations à la Fac au 204 et salle des Muses sont disponibles

https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations

pour le montage video j'utilise openshot, et je ne trouve pas ca complexe

losslesscut est excellent pour juste couper un morceau de video

handbrake permet de convertir des videos en 2 clics. Très efficace et simple

# traitement de texte

Nous apprenons à utiliser des logiciels comme LibreOffice https://framalibre.org/

Moins libre mais gratuit pour les particuliers onlyoffice s'installe par une ligne de commande linux

     flatpak install flathub org.onlyoffice.desktopeditors

# python

De nombreux exemples de logiciels ici https://github.com/arnaudrco/CROUS-micro-python/wiki

# références

A lire : présentation licence libre ANUMBY

![image](https://github.com/arnaudrco/exemples/assets/90700891/924c8d04-eb30-4727-ac62-920013d5c3ca)

https://github.com/arnaudrco/exemples/blob/main/presentation%20licence%20libre%20-%20v20190314.pdf

## [Sanctions américaines](https://www.union-syndicale-magistrats.org/sanctions-americaines-contre-le-juge-francais-de-la-cpi/)

Notre dépendance aux sociétés américaines fait peur ; je ne souhaite pas vivre le cauchemar d'un juge français du TPI ; raison de plus de passer au libre

Source : Nicolas Guillou 
"Lors du congrès de l’USM le 10 octobre 2025, Nicolas Guillou, juge français de la Cour pénale internationale (CPI), élu en décembre 2023, et présidant la Chambre préliminaire I sur la situation dans l’Etat de Palestine, est venu témoigner de sa mise sous sanctions par les États-Unis depuis août 2024. Il alerte sur les conséquences concrètes de ces sanctions et sur les menaces qu’elles font peser sur l’indépendance de la justice internationale et européenne."

I. L’impact pratique des sanctions américaines

De telles sanctions, initialement destinées à lutter contre le terrorisme ou le crime organisé, touchent aujourd’hui neuf magistrats de la CPI, avec des effets sur leur vie personnelle et quotidienne. Ces sanctions peuvent durer indéfiniment, créant une incertitude et une pression psychologique permanentes.
II. Ce que révèlent les sanctions sur l’État de droit en Europe

Ces sanctions révèlent la puissance extraterritoriale américaine, le déficit de souveraineté européenne. D’autres magistrats sont déjà concernés et des sanctions pourraient viser des juges européens dans des affaires économiques, fiscales ou pénales sensibles.
III. Les réponses à apporter face à cette menace

Les magistrats doivent rester indépendants et ne pas adapter leurs décisions par peur des sanctions. Il faut se souvenir du rôle central de la magistrature dans la démocratie et les droits humains, se situer dans une continuité historique de résistance face aux attaques contre l’État de droit, renforcer la solidarité au niveau international, informer et sensibiliser les citoyens aux dangers de ces attaques contre l’indépendance de la justice (impunité pour les puissants, corruption généralisée, recul des libertés).
Conclusion

Nous entrons dans une nouvelle ère mondiale marquée par l’instabilité, la remise en cause du multilatéralisme et la contestation croissante de la justice internationale par certains États. Les magistrats doivent garder espoir, défendre les valeurs démocratiques et faire vivre leur serment.

    « Dans un monde régi par la force, ce sont les militaires qui résistent.
    Dans un monde régi par le droit, ce sont les magistrats qui sont en première ligne. »



* [montage vidéo](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
* [sonic-pi](https://github.com/anumby-source/jouets/wiki/Musique#logiciel-sonic-pi)
* [Math](https://github.com/anumby-source/jouets/wiki/Mathh#musique)
* [Logiciels-libres-PC](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110)
* [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Éolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)