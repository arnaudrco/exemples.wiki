Répéteur WiFi à base esp testé ici en ligne de commande http://destroyedlolo.info/ESP/RepeteurWiFi/ ou en version C ici https://github.com/martin-ger/esp32_nat_router ou en microPython https://www.raspberryme.com/micropython-point-dacces-esp32-esp8266-ap/

![image](https://user-images.githubusercontent.com/90700891/191966655-70a8e538-7023-45b7-bb46-88dfedeb648d.png)

# avec l'interface arduino

Nous avons créé un routeur avec un SSID test

![image](https://user-images.githubusercontent.com/90700891/191842493-8dc02faf-ac83-42c6-ad4e-72aa4c6bfed9.png)

Sortie USB du module esp 

![image](https://user-images.githubusercontent.com/90700891/191843656-9217a125-d6ca-434c-b1e9-baffd96350a3.png)


Nous prenons un esp branché sur une prise USB et nous rentrons les commmandes en dialogant avec l'interface arduino

CMD>set ssid réseau_de_la_maison

>> SSID set (auto_connect = 1)

CMD>set password MdP_pour_la_maison

CMD>set ap_ssid nouveau_réseau

CMD>set ap_password MdP_nouveau_réseau

CMD>save

CMD>reset

# avec une interface web

Amusez vous à créer une interface web pour paramétrer votre routeur directement sur une page internet ! Les fichiers pour le module esp32 ou esp32-C3 sont disponibles sur https://github.com/martin-ger/esp32_nat_router/tree/master/build  

J'ai testé https://github.com/arnaudrco/exemples/blob/main/esp32_nat_router-master.zip. Après décompression du zip, sous Linux et en me plaçant dans le répertoire buid, j'utilise esptool.py :

esptool.py --chip esp32 --before default_reset --after hard_reset write_flash -z --flash_mode dio --flash_freq 40m --flash_size detect 0x1000 build/esp32/bootloader.bin 0x8000 build/esp32/partitions.bin 0x10000 build/esp32/firmware.bin

![image](https://user-images.githubusercontent.com/90700891/191967246-9eca288b-36d0-497b-8bf0-97e9af522d57.png)

# en Python

Amusez vous à programmer en MicroPython sur un esp avec https://RandomNerdTutorials.com. Le mot de passe du point d'accès créé est :

![image](https://user-images.githubusercontent.com/90700891/191968064-d57f9428-5011-4a0b-97d0-a40a978e146a.png)


try:
  import usocket as socket
except:
  import socket

import network

import esp
esp.osdebug(None)

import gc
gc.collect()

ssid = 'MicroPython-AP'
password = '123456789'

ap = network.WLAN(network.AP_IF)
ap.active(True)
ap.config(essid=ssid, password=password)

while ap.active() == False:
  pass

print('Connection successful')
print(ap.ifconfig())

def web_page():
  html = """<html><head><meta name="viewport" content="width=device-width, initial-scale=1"></head>
  <body><h1>Hello, World!</h1></body></html>"""
  return html

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind(('', 80))
s.listen(5)

while True:
  conn, addr = s.accept()
  print('Got a connection from %s' % str(addr))
  request = conn.recv(1024)
  print('Content = %s' % str(request))
  response = web_page()
  conn.send(response)
  conn.close()






