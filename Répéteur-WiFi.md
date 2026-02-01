8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Un répéteur WiFi est très pratique si la portée du réseau est insuffisante.

    esptool.py --chip esp32c2 --before default_reset --after hard_reset write_flash -z --flash_size detect 0x0 firmware_esp32c2/bootloader.bin 0x8000 firmware_esp32c2/partition-table.bin 0x10000 firmware_esp32c2/esp32_nat_router.bin

Pour réaliser un répéteur du réseau "NUMERICABLE-63"

<img width="498" height="674" alt="image" src="https://github.com/user-attachments/assets/5281ff76-661c-465e-85f2-21e6d7c929a4" />


https://github.com/martin-ger/esp32_nat_router

# [Python](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)

    ap = network.WLAN(network.AP_IF)
    ap.active(True)
    ap.config(essid=ssid, password=password)