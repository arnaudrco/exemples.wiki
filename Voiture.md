8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Réparer une voiture ? C'est compliqué et il faut des outils spécifiques. Mais je peux faire plein d'opérations simples comme changer la batterie, le liquide de refroidissement ou régler les phares. Avec une association, c'est encore mieux ! Ici j'accède à la sonde ODB d'un C4 Picasso sous le volant

![image](https://github.com/arnaudrco/exemples/assets/90700891/0848a1a3-552b-4834-89c8-7a4bfd7f7493)

# Lave vitre

Il ne faut pas toujours se fier aux sites de vente d'accessoires ; ici pour une C3 la panne venait d'un simple fusible de 10 A placé sous le capot avant.

<img width="890" height="833" alt="image" src="https://github.com/user-attachments/assets/b004b882-6c82-4c1d-94cf-8ac530f0ab06" />


# Ruissellement d'eau

Beaucoup de pluie et une voiture remplie d'eau à l'intérieur ? il faut démonter

<img width="791" height="445" alt="image" src="https://github.com/user-attachments/assets/1061697e-8fa6-4e8f-a9b1-3a705f97e9df" />

Il faut enlever la protection sous le capot en soulevant les vis plastiques

<img width="143" height="142" alt="image" src="https://github.com/user-attachments/assets/ada62df7-af20-4c58-8947-2955b3e4d830" />


# sonde OBD2 sur téléphone 

Le code "1234" ouvre la connexion bluetooth. Les sondes "elm327 bluetooth android" sont économiques ; pas besoin de fil

![image](https://github.com/arnaudrco/exemples/assets/90700891/ef49a8a4-008f-4abc-9579-b5d2b64580dc)

Pour interpréter les résultats cela reste mystérieux ; les applications android sont nombreuses ; j'ai essayé InCarDoc

![image](https://github.com/arnaudrco/exemples/assets/90700891/3177ac97-36a8-47d9-b5b5-d2a60c400fcb)

Je n'ai pas essayé les versions payantes ; le monde nouveau du diagnostic est prometteur  

![image](https://github.com/arnaudrco/exemples/assets/90700891/de591764-bef3-4d07-a4ea-34cb5534f3db)

# publication du Cambuis

Le repair café dans la publication du Garage associatif des Ulis

![image](https://github.com/arnaudrco/exemples/assets/90700891/a3208363-b7f3-4e95-b536-23e975063a2e)

# batterie usée

Les batteries sont souvent en panne mais plein de réparations sont réussies dans l'[Atelier-Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie) ; pour les voitures j'utilise un chargeur intelligent avec pulsation pour régénérer une batterie usée

![image](https://github.com/arnaudrco/exemples/assets/90700891/4e1e5054-fbbf-4b36-aaab-29601b434b20)


# sonde OBD2 filaire

![image](https://github.com/arnaudrco/exemples/assets/90700891/e00fa387-bbed-4208-a6eb-64c7ac0b5f4d)

Cette sonde était resté dans mon garage longtemps inutilisable sans trop de documentation ; installation sur prise USB pour un véhicule C4 : test de la sonde obd2 réussi avec la vitesse de 38400 bauds essayée par hasard !

![image](https://github.com/arnaudrco/exemples/assets/90700891/1a7a0bdc-6f6b-4748-b88c-4d22082fe299)

La sonde OBD2 clignote lors de la lecture des données

https://github.com/arnaudrco/exemples/assets/90700891/156d929a-62c1-404d-9aa6-648e03dd6eb2



La voiture donne une information pas toujours disponible pour l'utilisateur ; avec un outil de diagnostic de voiture OBD2, lecteur de code, détecteur automobile je dispose de plein d'information disponible en Bluetooth ou en WIFI

![image](https://github.com/arnaudrco/exemples/assets/90700891/0bc07376-eb6b-48b6-85ce-dcde9508a4d1)

Commentaire de Michel : Par exemple une voiture ne donne pas la consommation en l/h quand on ne roule pas. Le capteur OBD l'a révélé. C'était juste pour voir s'il y avait eu de défauts enregistrés, et regarder les autres paramètres. En fait il y a une foultitude de capteu

## logiciel scantool

Pour l'installer sous Linux

    sudo apt-get install scantool

![image](https://github.com/arnaudrco/exemples/assets/90700891/6463da95-8ffc-460e-80ba-21a2d542d039)

## Python

Certaines fonctions sont programmées en Python https://github.com/brendan-w/python-OBD

    Calculated Engine Load
    Engine Coolant Temperature
    Fuel Pressure
    Intake Manifold Pressure
    Engine RPM
    Vehicle Speed
    Timing Advance
    Intake Air Temp
    Air Flow Rate (MAF)
    Throttle Position
    Engine Run Time
    Fuel Level Input
    Number of warm-ups since codes cleared
    Barometric Pressure
    Ambient air temperature
    Commanded throttle actuator
    Time run with MIL on
    Time since trouble codes cleared
    Hybrid battery pack remaining life
    Engine fuel rate
    Vehicle Identification Number (VIN)

## valise de test

[EN COURS] versions libres des sondes de test

![image](https://github.com/arnaudrco/exemples/assets/90700891/7e262825-c587-47b0-a4c5-3a260bd09521)

https://github.com/VaAndCob/ESP32-OBD2-Gauge/blob/main/README.md

# Garage associatif des Ulis

Visite au GAU 

![image](https://github.com/arnaudrco/exemples/assets/90700891/9bfda23c-6191-4a9b-a340-91744d9a0caa)


Le Garage associatif des Ulis est une [association](http://garage.asso.ulis.free.fr/) bien sympathique

![image](https://github.com/arnaudrco/exemples/assets/90700891/9d4dc7f7-e935-431f-8f25-1bdc41c0a55b)


## réglage des phares d'une voiture

![image](https://github.com/arnaudrco/exemples/assets/90700891/d213f2a1-d076-4ce0-91d9-ba9190839179)

Réglage avec une clé Allen 

![image](https://github.com/arnaudrco/exemples/assets/90700891/ea279569-7f71-42f0-bb01-e8f3c5e5f090)

# références

## logiciels de diagnostic

https://samhobbs.co.uk/2015/04/scantool-obdii-car-diagnostic-software-linux

## sonde [esp32-obd2](https://github.com/akos-sereg/esp32-obd2-v2/tree/master#esp32-obd2-v2)

![image](https://github.com/arnaudrco/exemples/assets/90700891/d0627999-f2b4-43ff-a3a4-b423fa43a04c)

Cette sonde visualise quelques services (PID) 

    char *obd2_request_calculated_engine_load() { return "01 04"; }
    char *obd2_request_engine_rpm() { return "01 0C"; }
    char *obd2_request_engine_coolant_temp() { return "01 05"; }
    char *obd2_request_fuel_level() { return "01 2F"; }
    char *obd2_request_battery_voltage() { return "01 42"; }
    char *obd2_request_intake_air_temperature() { return "01 0F"; }
    char *obd2_request_ambient_air_temperature() { return "01 46"; }
    char *obd2_request_abs_barometric_pressure() { return "01 33"; }

bibliothèque ELMduino avec un exemple de communication ici

https://github.com/PowerBroker2/ELMduino/blob/master/examples/ESP32_test/ESP32_test.ino

## liste des services OBD2

les Services (PID) standards sur [wikipedia](https://en.wikipedia.org/wiki/OBD-II_PIDs#Service_01)

1. [Atelier-Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
1. [Fresque](https://github.com/arnaudrco/visio/wiki/Fresque)
1. [Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
1. [Status de l'association](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
1. [Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
1. [Tiers Lieu 2020](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
1. [Zéro déchet 2021](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)
1. [Visio OTOMAT 2021-2022](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Low-Tech 2023](https://github.com/arnaudrco/visio/wiki/Low-Tech)
1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [changer-les-usages](https://github.com/arnaudrco/visio/wiki/CLIMAT#changer-les-usages)
1. [Repair Café à Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
1. [Olympiade et appels à projets](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
*   [Video](https://github.com/arnaudrco/visio/wiki/Video)
*  [Mode-d'emploi-pour-ajouter-des-animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
*  [Mode-d'emploi-pour-ajouter-des-articles](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-articles)