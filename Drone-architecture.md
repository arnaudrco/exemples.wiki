8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog 

Comprendre l'utilisation d'un drone ? la fusion des informations des multiples capteurs ? un petit tour vers les [quaternions](https://github.com/anumby-source/jouets/wiki/Math#hamilton) et la simulation va nous aider. Merci à Gilles de Villebon et Chris de Bures pour leur aide

# Fusion de données

simulation de drone multicapteurs

## Fusion de [données inertielles et magnétiques](https://fr.mathworks.com/help/fusion/ug/Estimating-Orientation-Using-Inertial-Sensor-Fusion-and-MPU-9250.html)

source [mathworks](https://fr.mathworks.com/help/fusion/ug/Estimating-Orientation-Using-Inertial-Sensor-Fusion-and-MPU-9250.html)

<img width="753" height="295" alt="image" src="https://github.com/user-attachments/assets/3eafadf8-2838-4443-88df-3e8731204a9d" />

Une "simple" fonction Fusion pour fusionner les données

https://github.com/micropython-IMU/micropython-fusion

    imu = MPU9150('X')  # Instantiate IMU (default orientation)

    async def read_coro():
       imu.mag_trigger()  # Hardware dependent: trigger a nonblocking read
       await asyncio.sleep_ms(20)  # Wait for mag to be ready
       return imu.accel.xyz, imu.gyro.xyz, imu.mag_nonblocking.xyz
       # Returned (ax, ay, az), (gx, gy, gz), (mx, my, mz)

    fuse = Fusion(read_coro)

### [algo](https://ahrs.readthedocs.io/en/stable/filters/madgwick.html)banc de test [boussole-gyroscope-BNO055](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)

C'est magique ; l'algo de Sebastian Madgwick réduit considérablement les calculs de filtrage Kalman ; il fusionne les 3 données acceleration, 3 vitesses de rotation et 3 moments magnétiques.

<img width="635" height="325" alt="image" src="https://github.com/user-attachments/assets/1b56ecb5-7e94-4a37-aca7-3e24098b68dc" />

Pour les passionnés, l'article d'origine (thèse de Madgwick) qui précise le couplage :

https://courses.cs.washington.edu/courses/cse466/14au/labs/l4/madgwick_internal_report.pdf

<img width="656" height="309" alt="image" src="https://github.com/user-attachments/assets/67eeaae9-4b4c-4e55-9ca6-13bde16f775d" />

### implantation matérielle

de nouvelles puces intègre le calcul comme bno 055

<img width="229" height="220" alt="image" src="https://github.com/user-attachments/assets/0657d499-1b33-4e2b-ba2f-9cbb4c9b9d79" />

Le bno 055 réalise le calcul sur les 9 paramètres "9DOF" directement dans la puce

<img width="570" height="529" alt="image" src="https://github.com/user-attachments/assets/349bdd91-a750-4d30-a5e7-9bf0083da039" />

un simple arduino suffit

<img width="724" height="199" alt="image" src="https://github.com/user-attachments/assets/4dd5c03e-6721-48b0-8157-2f031cc4af05" />


## flot optique PWM3901

<img width="506" height="387" alt="image" src="https://github.com/user-attachments/assets/feb2f013-b775-45f1-b83a-3890d9221aaa" />

Architecture

<img width="745" height="428" alt="image" src="https://github.com/user-attachments/assets/60e7dcdb-1709-435d-885f-c59c4c56b22c" />


# Simulation avec MatLab

source [mathworks](https://fr.mathworks.com/discovery/drone-simulation.html?s_tid=srchtitle_site_search_1_drone)

<img width="806" height="219" alt="image" src="https://github.com/user-attachments/assets/fa097e4c-0fc7-4e9b-8fa8-3e7083d899ba" />


La simulation constitue une étape importante dans le développement des drones. [MATLAB®](https://fr.mathworks.com/products/matlab.html) et [UAV Toolbox](https://fr.mathworks.com/help/uav/index.html) supportent la simulation drone et vous permettent de :

* Comprendre la dynamique des drones et réaliser des études de compromis avant la création de prototypes
*  [Régler les paramètres et les modèles](https://fr.mathworks.com/help/uav/ug/tuning-waypoint-follower-for-fixed-wing.html) avant leur chargement dans le drone
*  Tester la robustesse des modèles et des algorithmes dans des conditions limites sans compromettre le drone
*  Créer un [environnement virtuel](https://fr.mathworks.com/help/uav/ug/uav-scenario-tutorial.html) adapté aux cas de test
*  Exécuter rapidement plusieurs scénarios et cas de test

En règle générale, la création d'une [simulation drone](https://fr.mathworks.com/help/uav/scenario-simulation.html?s_tid=CRUX_lftnav) inclut les composants suivants, qui peuvent être développés dans MATLAB® et [Simulink®](https://fr.mathworks.com/products/simulink.html) :

* [Le modèle dynamique du drone](https://fr.mathworks.com/help/uav/ref/guidancemodel.html) (modèle physique) composé des équations du mouvement du drone
* [Le modèle de contrôle de vol du drone](https://fr.mathworks.com/help/uav/guidance-navigation-and-control.html) pour modéliser la logique de contrôle du drone
* [Les modèles de capteurs](https://fr.mathworks.com/help/uav/ug/choose-a-sensor-for-3d-simulation.html) pour simuler les capteurs du drone comme le [GPS](https://fr.mathworks.com/help/uav/ref/gpssensor-system-object.html) et l'[INS](https://fr.mathworks.com/help/uav/ref/inssensor-system-object.html)
* Les algorithmes autonomes pour [percevoir l'environnement et identifier les obstacles](https://fr.mathworks.com/help/uav/ug/depth-and-semantic-visual-with-ue4.html)
* L'environnement de simulation, comme [Cuboid World](https://fr.mathworks.com/help/uav/ref/uavscenario.html) et [Unreal Engine®](https://fr.mathworks.com/help/uav/ug/3d-simulation-for-unmanned-aerial-vehicles.html), qui sont des environnements virtuels créés pour tester les algorithmes et visualiser le comportement du vol


# Simulation de vol

<img width="786" height="303" alt="image" src="https://github.com/user-attachments/assets/7241c5aa-4337-4f1e-905d-2cad6c2bf8d7" />


essayez un vol simple avec Mission Planner
https://linuxtut.com/fr/e07bb935e853d20da2d0/

Installer [Mission Planner](https://ardupilot.org/planner/docs/mission-planner-installation.html)
Mission Planner was designed for native Windows installation. However, it is possible to use it under Linux (with some occasional issues) and there is a Beta version for Android OS.

[Scripts](https://ardupilot.org/planner/docs/using-python-scripts-in-mission-planner.html#using-python-scripts-in-mission-planner) Python 

https://ardupilot.org/planner/docs/using-python-scripts-in-mission-planner.html

# Références

[Filtre_de_Kalman](https://fr.wikipedia.org/wiki/Filtre_de_Kalman)

Vidéo

https://www.youtube.com/watch?v=HCd-leV8OkU
https://www.youtube.com/watch?v=qCZ2UTgLM_g
https://www.youtube.com/watch?v=DbE4PMgqp3s
https://www.youtube.com/watch?v=-yB52SMUqKw

Code bno 055

[Simple_BNO055_First_Test](https://github.com/ZHomeSlice/Simple_BNO055/blob/main/Examples/Simple_BNO055_First_Test/Simple_BNO055_First_Test.ino)

Sur le site

1. [boussole-gyroscope-BNO055](https://github.com/anumby-source/developpement-voiture/wiki/Acc%C3%A9l%C3%A9rom%C3%A8tre-boussole-gyroscope-BNO055)
1. [simulateur-de-vol](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
1. [instruments-de-vol](https://github.com/anumby-source/jouets/wiki/instruments-de-vol)
1. [Telemetre](https://github.com/arnaudrco/exemples/wiki/Telemetre)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Générateur-de-signaux](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateur-de-signaux)
1. [Convertisseur-de-tension-:-doubleur-tripleur-et-buck](https://github.com/arnaudrco/exemples/wiki/Convertisseur-de-tension-:-doubleur-tripleur-et-buck)
1. [Oscilloscope](https://github.com/arnaudrco/exemples/wiki/Oscilloscope)
1. [Math](https://github.com/anumby-source/jouets/wiki/Math)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)


[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
