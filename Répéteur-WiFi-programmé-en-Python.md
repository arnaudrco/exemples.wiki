Un répéteur WiFi est très pratique si la portée du réseau est insuffisante.

![image](https://user-images.githubusercontent.com/90700891/191966655-70a8e538-7023-45b7-bb46-88dfedeb648d.png)

Amusez vous à réaliser un répéteur WiFi à base esp testé ici en ligne de commande sur l’interface arduino [ici](http://destroyedlolo.info/ESP/RepeteurWiFi/) ou sur une page web  [ici](https://github.com/martin-ger/esp32_nat_router) ou en microPython [ici](https://www.raspberryme.com/micropython-point-dacces-esp32-esp8266-ap/)

# Avec l'interface arduino

Nous avons créé un routeur avec un SSID test

![image](https://user-images.githubusercontent.com/90700891/191842493-8dc02faf-ac83-42c6-ad4e-72aa4c6bfed9.png)

Nous prenons un esp neuf préprogrammé en usine en langage [LUA](https://fr.wikipedia.org/wiki/NodeMCU) et branché sur une prise USB et nous rentrons les commandes en dialoguant avec l'interface arduino/ L'interface est un interpréteur de commande qui retourne à chaque appui sur la touche entrée CMD>

CMD>set ssid réseau_de_la_maison

>> SSID set (auto_connect = 1)

CMD>set password MdP_pour_la_maison

CMD>set ap_ssid nouveau_réseau

CMD>set ap_password MdP_nouveau_réseau

CMD>save

CMD>reset


# Avec une interface web

Amusez vous à créer une interface web pour paramétrer votre routeur directement sur une page internet ! Les fichiers pour le module esp32 ou esp32-C3 sont disponibles sur https://github.com/martin-ger/esp32_nat_router/tree/master/build. J'ai testé https://github.com/arnaudrco/exemples/blob/main/esp32_nat_router-master.zip. Après décompression du zip, sous Linux et en me plaçant dans le répertoire buid, j'utilise esptool.py :

     esptool.py --chip esp32 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x1000 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin

La sortie USB du module esp sur une interface arduino donne alors : 

![image](https://user-images.githubusercontent.com/90700891/191843656-9217a125-d6ca-434c-b1e9-baffd96350a3.png)

Le module esp devient alors un site internet avec une page web pour paramétrer le routeur

![image](https://user-images.githubusercontent.com/90700891/191967246-9eca288b-36d0-497b-8bf0-97e9af522d57.png)

voila, votre répéteur est créé !

# en Python

Nous allons utiliser le micro-programme MicroPython avec le tuto disponible [ici](https://github.com/arnaudrco/CROUS-micro-python/wiki)

Amusez vous à programmer en MicroPython sur un esp avec https://RandomNerdTutorials.com. Le mot de passe du point d'accès créé est :

![image](https://user-images.githubusercontent.com/90700891/191968064-d57f9428-5011-4a0b-97d0-a40a978e146a.png)

code disponible [ici](https://github.com/arnaudrco/exemples/blob/main/boot.py)






