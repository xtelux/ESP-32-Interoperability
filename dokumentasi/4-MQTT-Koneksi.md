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

jalankan <code>mpremote connect COM5 run wifi.py</code>


### Instalasi library MQTT pada ESP32
Library yang digunakan adalah umqtt.simple. ESP32 harus sudah
terhubung ke Wi-Fi dan memiliki akses internet agar dapat mengunduh
paket melalui mip.
<code>mpremote connect COM5 mip install umqtt.simple</code>

Verifikasi bahwa library dapat diimpor
<code>mpremote connect COM5 exec "from umqtt.simple import MQTTClient; print('MQTT READY')" </code>

#### Implementasi MQTT menunggu perintah 1 = ON dan 0 OFF
```py
import network
import time
from machine import Pin
from umqtt.simple import MQTTClient

# -----------------------------
# Konfigurasi Wi-Fi
# -----------------------------
SSID = "NAMA_WIFI"
WIFI_PASSWORD = "PASSWORD_WIFI"

# -----------------------------
# Konfigurasi MQTT
# -----------------------------
MQTT_HOST = "172.17.80.63"
MQTT_PORT = 1883
MQTT_TOPIC = b"test/led"
CLIENT_ID = b"ESP32-BILLAH"

# Isi jika broker mewajibkan autentikasi.
# Jika broker mengizinkan anonymous, biarkan None.
MQTT_USER = None
MQTT_PASSWORD = None

# -----------------------------
# Konfigurasi LED
# -----------------------------
LED_PIN = 2
led = Pin(LED_PIN, Pin.OUT)
led.off()


def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)

    if not wlan.isconnected():
        print("Menghubungkan ke Wi-Fi...")
        wlan.connect(SSID, WIFI_PASSWORD)

        timeout = 20
        while not wlan.isconnected() and timeout > 0:
            print("Menunggu Wi-Fi...")
            time.sleep(1)
            timeout -= 1

    if not wlan.isconnected():
        raise RuntimeError("Gagal terhubung ke Wi-Fi")

    print("Wi-Fi terhubung")
    print("IP Address:", wlan.ifconfig()[0])
    return wlan


def on_message(topic, msg):
    print("Topic  :", topic.decode())
    print("Pesan  :", msg.decode())

    if msg == b"1":
        led.on()
        print("LED ON")
    elif msg == b"0":
        led.off()
        print("LED OFF")
    else:
        print("Perintah tidak dikenal. Gunakan 1 atau 0.")


def connect_mqtt():
    client = MQTTClient(
        CLIENT_ID,
        MQTT_HOST,
        port=MQTT_PORT,
        user=MQTT_USER,
        password=MQTT_PASSWORD,
        keepalive=60
    )

    client.set_callback(on_message)
    client.connect()
    print("Terhubung ke MQTT Broker")

    client.subscribe(MQTT_TOPIC)
    print("Subscribe topic:", MQTT_TOPIC.decode())

    return client


def main():
    connect_wifi()
    client = connect_mqtt()

    print("Menunggu perintah MQTT...")

    while True:
        try:
            client.check_msg()
            time.sleep(0.1)
        except OSError as error:
            print("Koneksi MQTT terputus:", error)
            print("Mencoba menghubungkan ulang...")
            time.sleep(3)

            try:
                connect_wifi()
                client = connect_mqtt()
            except Exception as reconnect_error:
                print("Koneksi ulang gagal:", reconnect_error)
                time.sleep(5)


if __name__ == "__main__":
    main()
```

```cmd
mpremote connect COM5 fs cp main.py :main.py
jika tidak berhasil reset
mpremote connect COM5 reset
```





