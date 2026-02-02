8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Un répéteur WiFi est très pratique si la portée du réseau est insuffisante. Les modèles commerciaux sont souvent peu pratiques et peu évolutifs. L'accès de ma box était en panne : les appareils accèdent à un galet wifi de dépannage sans changer tous les accès ; très économique aussi : je le branche sur un chargeur USB et il suffit d'un petit contrôleur 

<img width="515" height="723" alt="image" src="https://github.com/user-attachments/assets/4148683a-148f-4354-902c-b38106bf8479" />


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

# [Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)

    ap = network.WLAN(network.AP_IF)
    ap.active(True)
    ap.config(essid=ssid, password=password)

# fonctionnement

programme minimum en C

<img width="863" height="527" alt="image" src="https://github.com/user-attachments/assets/4901d3b3-87c0-42a0-8695-1da7e9da146b" />
