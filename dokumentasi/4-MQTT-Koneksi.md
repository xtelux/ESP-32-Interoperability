## Instalasi MQTT pada ESP32 dengan MicroPython
Dokumentasi ini menjelaskan cara menyiapkan ESP32 agar dapat terhubung
ke jaringan Wi-Fi dan MQTT Broker Mosquitto. ESP32 akan berlangganan
(subscribe) ke topik test/led.

Perintah menyelahkan LED ON = 1 dan OFF = 0. 
Catatan: Contoh program menggunakan GPIO 2. Tidak semua papan ESP32
menggunakan GPIO 2 sebagai LED bawaan. Sesuaikan LED_PIN dengan
papan dan rangkaian yang digunakan. Beberapa LED bersifat aktif-LOW

### Instalisasi 
- pip install esptool
  ```cmd
  pip install esptool
  esptool --port COM5 erase_flash
  esptool --port COM5 --baud 115200 write_flash -z 0x1000 ESP32_GENERIC-20260824-v1.29.0.bin
  ```
  
- pip install mpremote
  ```cmd
  pip install mpremote
  mpremote connect COM5


### Studi kasus
#### Menghubungkan ESP ke Wifi
```py
import network
import time

SSID = "NAMA_WIFI"
PASSWORD = "PASSWORD_WIFI"

wlan = network.WLAN(network.STA_IF)
wlan.active(True)

if not wlan.isconnected():
    print("Menghubungkan ke Wi-Fi...")
    wlan.connect(SSID, PASSWORD)

    timeout = 20
    while not wlan.isconnected() and timeout > 0:
        print("Menunggu koneksi...")
        time.sleep(1)
        timeout -= 1

if wlan.isconnected():
    print("Wi-Fi terhubung!")
    print("IP Address :", wlan.ifconfig()[0])
    print("Subnet Mask:", wlan.ifconfig()[1])
    print("Gateway    :", wlan.ifconfig()[2])
    print("DNS        :", wlan.ifconfig()[3])
else:
    print("Gagal terhubung ke Wi-Fi.")
```
