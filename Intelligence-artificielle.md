8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# Réparer par IA

message de Franco : "Merci à Claude opus 5.5 pour son aide, toute la démarche de tests. Que c'est bien l'IA"

<img width="362" height="302" alt="image" src="https://github.com/user-attachments/assets/d991f760-5b83-4fe7-97a4-950d06bb42e0" />

[Pompe](https://github.com/arnaudrco/exemples/wiki/Pompe-Kitesurf)

# A Surveiller

Quelle traduction trompeuse de l'anglais intelligence ; pourquoi alors ne pas traduire CIA en agence de surveillance et le MI5 en agence intelligente ? 

<img width="552" height="368" alt="image" src="https://github.com/user-attachments/assets/e815f016-db5c-4047-b851-86acd000fbfa" />

Ne faites plus d'études. Vraiment ? Thierry ( Verrières ) , est content de ne plus donner des cours d'électronique. Le développement de code a été complètement transformé. Apprenez à comprendre l'IA ! l'IA est une thématique qui va demander de la sobriété. 

Avons nous besoin de l'IA et d'énormes data centers ? Nos usages vont donner la réponse. Je l'utilise pour rédiger des références, pour des programmes informatiques, et même ici pour un escape game dans un mariage ! Lire [Bien‐être-sobriété-frugalité](https://github.com/arnaudrco/visio/wiki/Bien%E2%80%90%C3%AAtre-sobri%C3%A9t%C3%A9-frugalit%C3%A9)  

# IA presentée à la journée des associations 2026

<img width="891" height="493" alt="image" src="https://github.com/user-attachments/assets/793fc932-b0b5-4ecf-9391-20df2b3efcfe" />

Projet préparé par Chris de Bures ; ce qui est étonnant c'est que la méthode n'a pas changé depuis des années ; l'application Grand modèle de langage (LLM) par contre est récente

# Souveraineté numérique


"A la veille de l’ouverture de VivaTech, le Premier ministre a annoncé 655 millions d’euros supplémentaires pour l’IA dans le cadre de France 2030. Derrière cette enveloppe destinée à soutenir les infrastructures, les entreprises et la recherche, le gouvernement assume désormais une préoccupation centrale : réduire la dépendance aux technologies américaines après s’être fait “couper le robinet” d’accès aux modèles d’Anthropic par la Maison Blanche."

Souce : https://www.usine-digitale.fr/intelligence-artificielle/souverainete-numerique-alors-quanthropic-a-coupe-le-robinet-claude-fable-la-france-debloque-655-millions-deuros-pour-assurer-son-autonomie-dans-lintelligence-artificielle.YNUUJ7YGVBA23G3OTI5TH6GGZQ.html

Pierre Haski a propos d'Anthropic ( Obs juin 2026 )

<img width="110" height="151" alt="image" src="https://github.com/user-attachments/assets/7f144bd7-80b7-4c8c-bf4d-d81598124db2" />

# Test de performance

[Recyclage-PC](https://github.com/arnaudrco/exemples/wiki/Recyclage-PC)

comment avoir une idée de la performance d'un PC ? La performance d'un PC pour utuiliser des logiciels IA dépend de la carte graphique ; les calculs sont réalisés par la carte principalement ; depuis 2009, toutes les cartes utilisent OpenCL

## openCL

Les logiciels de test ne manquent pas ; OpenCL est libre ; suivant le processeur, des bibliothèques seront demandées ( INTEL ou AMD )

    git clone https://github.com/ProjectPhysX/OpenCL-Benchmark.git
    cd OpenCL-Benchmark
    chmod +x make.sh
    ./make.sh

Le test  est lent ; j'ai installé clpeak qui ne s'execute pas directement ; le test est moins précis mais plus rapide

<img width="560" height="349" alt="image" src="https://github.com/user-attachments/assets/c59c6e29-ecff-4832-8d2f-5fcdf4c33022" />

l'outil clpeak se lance en ligne de commande en se plaçant sur le dossier (build)

    ./clpeak

https://github.com/krrishnarraj/clpeak

## Tesla

Platform: NVIDIA CUDA
  Device: Tesla V100-SXM2-16GB
    Driver version  : 390.77 (Linux x64)
    Compute units   : 80
    Clock frequency : 1530 MHz

    Global memory bandwidth (GBPS)
      float   : 767.48
      float2  : 810.81
      float4  : 843.06
      float8  : 726.12
      float16 : 735.98

    Single-precision compute (GFLOPS)
      float   : 15680.96
      float2  : 15674.50
      float4  : 15645.58
      float8  : 15583.27
      float16 : 15466.50

    No half precision support! Skipped

    Double-precision compute (GFLOPS)
      double   : 7859.49
      double2  : 7849.96
      double4  : 7832.96
      double8  : 7799.82
      double16 : 7740.88

    Integer compute (GIOPS)
      int   : 15653.47
      int2  : 15654.40
      int4  : 15655.21
      int8  : 15659.04
      int16 : 15608.65

    Transfer bandwidth (GBPS)
      enqueueWriteBuffer         : 10.64
      enqueueReadBuffer          : 11.92
      enqueueMapBuffer(for read) : 9.97
        memcpy from mapped ptr   : 8.62
      enqueueUnmap(after write)  : 11.04
        memcpy to mapped ptr     : 9.16

    Kernel launch latency : 7.22 us

## avec un simple processeur i5

<img width="580" height="531" alt="image" src="https://github.com/user-attachments/assets/ca810600-d1b8-467f-8964-7548e724f578" />

Pas de carte graphique sur ce PC ; les vitesses de transfert sont correctes

    Transfer bandwidth (GBPS)
      enqueueWriteBuffer              : 7.67
      enqueueReadBuffer               : 7.73
      enqueueWriteBuffer non-blocking : 7.87
      enqueueReadBuffer non-blocking  : 7.76
      enqueueMapBuffer(for read)      : 14017.52
        memcpy from mapped ptr        : 7.81
      enqueueUnmap(after write)       : 8596.81
        memcpy to mapped ptr          : 7.75

    Kernel launch latency : 7.13 us

# [IA pour jeux](https://github.com/anumby-source/developpement-voiture/wiki#pr%C3%A9paration-des-robots-2026)

# [PC](https://github.com/arnaudrco/exemples/wiki/Recyclage-PC) 

Recyclage de PC anciens

# le paradoxe de Moravec

Yann LeCun aime citer le paradoxe de Moravec "nous réalisons sans effort des taches souvent les plus difficiles à automatiser. À l'inverse, certaines tâches intellectuelles complexes sont relativement faciles pour une machine"

<img width="719" height="391" alt="image" src="https://github.com/user-attachments/assets/918512a1-eba9-4c35-8a45-c9115fe91038" />


# Data Center

Lire le rapport du SHIFT [Intelligence artificielle, données, calculs : quelles infrastructures dans un monde décarboné ?](https://theshiftproject.us2.list-manage.com/track/click?u=cbe9be2fac311a9f76c543bbd&id=324ed48b68&e=21eb08ae33)

<img width="564" height="335" alt="image" src="https://github.com/user-attachments/assets/c5cbff07-69fd-4ea9-87d0-a5a9884e7098" />

## souveraineté

C'est très inquiétant selon le rapport Oliver Wyman. Lire [92-des-donnees-europeennes-sont-stockees-aux-etats-unis](https://dcmag.fr/une-question-de-souverainete-92-des-donnees-europeennes-sont-stockees-aux-etats-unis/)

<img width="511" height="280" alt="image" src="https://github.com/user-attachments/assets/c8e3644f-dbd9-4b5f-a345-9b3042b99bfc" />

La France a des atouts avec [ASN](https://www.lemonde.fr/economie/article/2024/11/04/asn-fabricant-strategique-de-cables-telecoms-sous-marins-nationalise-par-l-etat_6376070_3234.html) ( 30% des câbles sous marin), en data center avec Scaleway ou OVH, l'Europe avec le programme IRIS2 ( 264 satellites)

<img width="556" height="371" alt="image" src="https://github.com/user-attachments/assets/396fe007-6125-4f0b-a8b3-fe1aa303ea1f" />


# IA et réparation

Comment éviter le sujet ? Pourquoi l'aborder dans le cadre de la réparation ?

donner des références, un dictionnaire pour comprendre les termes souvent en anglais , dans le cadre repair académie des formations internes ou ouvertes au public

les usages qui conditionnent les métiers de demain

* reconnaissance vocale avec un robot à [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* vidéo [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
* texte en présentant les possibilités de IA générative et ses limites pour ChatGTP 

Pour les enfants, des démonstrateurs et des formations ( Bures, Orsay )


# références

## IESF

Deep learning : introduction aux réseaux de neurones profonds

![image](https://github.com/user-attachments/assets/41385438-41c7-4eb4-b02a-ed60c3667a73)


Presentation de Pascal Maryniak [ici]( https://github.com/arnaudrco/visio/blob/main/20240606_pr%C3%A9sentation_deeplearning_IESF.pdf)

Exemple : lire les modèles de réseaux pour le traitement des données textuelles  utilisés par ChatGTP 

![image](https://github.com/arnaudrco/exemples/assets/90700891/78310036-6089-4178-b9f9-9ef219c6ce70)

Résumé  [ici](https://github.com/arnaudrco/exemples/blob/main/20240606_principes_IA_apprentissage-profond_PMK.pdf)


D'après le Fonds Monétaire International, l'intelligence artificielle aura un impact sur 60% des emplois dans les pays économiquement avancés, et seulement sur 26% dans les pays à faible revenu. L'institution alerte sur le risque d'aggravation des inégalités sociales au niveau mondial. Source : https://www.lemondeinformatique.fr/actualites/lire-l-ia-impactera-40-des-emplois-dans-le-monde-selon-le-fmi-92668.html

## impact sur les métiers

![image](https://github.com/arnaudrco/exemples/assets/90700891/28ede602-6875-43eb-bf8d-89553cf38cc5)


https://www.strategie.gouv.fr/sites/strategie.gouv.fr/files/atoms/files/revue_personnel_-s._benhamou-_intelligence_artificielle.pdf

Les usages de l’intelligence artificielle d'Olivier Ezratty

![image](https://github.com/arnaudrco/exemples/assets/90700891/cddfa72e-3b5e-48c3-88b1-d2f023d9261a)


## dictionnaire

![image](https://github.com/arnaudrco/exemples/assets/90700891/0d132d09-4c48-4c37-96a2-b84a950ee25b)

![image](https://github.com/arnaudrco/exemples/assets/90700891/0cab38d2-f683-47f5-9280-6d7bfb1a026c)

![image](https://github.com/arnaudrco/exemples/assets/90700891/99ede8f9-7450-42a9-8942-a11bb0db89b5)

# application dans l'industrie

Extrait du rapport CFTC n°182 de Thomas Panouillé

<img width="801" height="684" alt="image" src="https://github.com/user-attachments/assets/c77574c1-5914-4c18-bd8a-8b235e004546" />


# Liens 

* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)

1. [Projet Anumby](https://github.com/anumby-source/developpement-voiture/wiki)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Développement-IA-en-python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)


