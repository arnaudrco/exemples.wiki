Répéteur WiFi à base esp testé ici en ligne de commande http://destroyedlolo.info/ESP/RepeteurWiFi/ ou en version C ici https://github.com/martin-ger/esp32_nat_router ou en microPython https://www.raspberryme.com/micropython-point-dacces-esp32-esp8266-ap/

![image](https://user-images.githubusercontent.com/90700891/191966655-70a8e538-7023-45b7-bb46-88dfedeb648d.png)

# avec l'interface arduino

Nous avons créé un routeur avec un SSID test

![image](https://user-images.githubusercontent.com/90700891/191842493-8dc02faf-ac83-42c6-ad4e-72aa4c6bfed9.png)

Nous prenons un esp branché sur une prise USB et nous rentrons les commmandes en dialogant avec l'interface arduino

CMD>set ssid réseau_de_la_maison

>> SSID set (auto_connect = 1)

CMD>set password MdP_pour_la_maison

CMD>set ap_ssid nouveau_réseau

CMD>set ap_password MdP_nouveau_réseau

CMD>save

CMD>reset

Sortie USB du module esp 

![image](https://user-images.githubusercontent.com/90700891/191843656-9217a125-d6ca-434c-b1e9-baffd96350a3.png)

# avec une interface web





