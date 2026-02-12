8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Un répéteur WiFi est très pratique si la portée du réseau est insuffisante. Les modèles commerciaux sont souvent peu pratiques et peu évolutifs. L'accès de ma box était en panne : les appareils accèdent à un galet wifi de dépannage sans changer tous les accès ; très économique aussi : je le branche sur un chargeur USB et il suffit d'un petit contrôleur 

<img width="515" height="723" alt="image" src="https://github.com/user-attachments/assets/4148683a-148f-4354-902c-b38106bf8479" />

# répéteur monté dans un lego

<img width="412" height="607" alt="image" src="https://github.com/user-attachments/assets/323ff1a1-7453-4849-848f-0fba9ff32ac5" />

## installation

### Flashing Instructions

ESP32:

```bash
esptool.py --chip esp32 \
--before default_reset --after hard_reset write_flash \
-z --flash_mode dio --flash_freq 40m --flash_size detect \
0x1000 firmware_esp32/bootloader.bin \
0x8000 firmware_esp32/partition-table.bin \
0x10000 firmware_esp32/esp32_nat_router.bin
```

ESP32-C2:

```bash
esptool.py --chip esp32c2 \
--before default_reset --after hard_reset write_flash \
-z --flash_size detect \
0x0 firmware_esp32c2/bootloader.bin \
0x8000 firmware_esp32c2/partition-table.bin \
0x10000 firmware_esp32c2/esp32_nat_router.bin
```

ESP32-C3:

```bash
esptool.py --chip esp32c3 \
--before default_reset --after hard_reset write_flash \
-z --flash_size detect \
0x0 firmware_esp32c3/bootloader.bin \
0x8000 firmware_esp32c3/partition-table.bin \
0x10000 firmware_esp32c3/esp32_nat_router.bin
```

ESP32-S3:

```bash
esptool.py --chip esp32s3 \
--before default_reset --after hard_reset write_flash \
-z --flash_size detect \
0x0 firmware_esp32s3/bootloader.bin \
0x8000 firmware_esp32s3/partition-table.bin \
0x10000 firmware_esp32s3/esp32_nat_router.bin
```

Pour réaliser un répéteur du réseau "NUMERICABLE-63"

<img width="498" height="674" alt="image" src="https://github.com/user-attachments/assets/5281ff76-661c-465e-85f2-21e6d7c929a4" />

La page d'accueil

<img width="579" height="460" alt="image" src="https://github.com/user-attachments/assets/05ff8034-fd2e-478a-b773-b00f9461ec61" />

```
                              ESP32 NAT Router
                        ┌───────────────────────┐
                        │                       │
   Internet ◄──────────►│  STA            AP    │◄──────────► Internal
  (Upstream)            │  Interface  Interface │              Clients
                        │                       │
                        └───────────────────────┘
```

SOurce https://github.com/martin-ger/esp32_nat_router

[FIRMWARE](https://github.com/arnaudrco/exemples/blob/main/esp32_nat_router-master.zip)

# fonctionnement

programme minimum en C

<img width="863" height="527" alt="image" src="https://github.com/user-attachments/assets/4901d3b3-87c0-42a0-8695-1da7e9da146b" />


# [Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)

    ap = network.WLAN(network.AP_IF)
    ap.active(True)
    ap.config(essid=ssid, password=password)


[version Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)

# avec prise ethernet

<img width="662" height="272" alt="image" src="https://github.com/user-attachments/assets/1ce09702-c7cc-46bd-af19-dcbf446e79ec" />

avec un arduino

<img width="281" height="500" alt="image" src="https://github.com/user-attachments/assets/22280be6-6383-4866-800a-b781930bada8" />

https://mischianti.org/esp32-ethernet-enc28j60-with-plain-http-and-ssl-https/

1. [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Escape Game](https://github.com/arnaudrco/exem

1. [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
1. [ Lire-sa-consommation-avec-un-module-PZEM](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
1. [ Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
1. [un répéteur wifi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [les logiciels de domotique](https://github.com/arnaudrco/exemples/wiki/Domotique#automatismes)
1. [Pour aller plus loin pour connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)

