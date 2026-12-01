## MQTT WebSocket – ESP32 LED
### Pendahuluan
Dokumentasi ini menjelaskan implementasi komunikasi MQTT (Message Queuing Telemetry Transport) menggunakan protokol WebSocket untuk mengendalikan LED pada ESP32 melalui aplikasi web berbasis HTML, Tailwind CSS, dan JavaScript.

Sistem menggunakan Mosquitto sebagai MQTT Broker yang berjalan di Docker. Aplikasi web berkomunikasi dengan broker melalui MQTT over WebSocket, sedangkan ESP32 berkomunikasi menggunakan MQTT TCP.

Dengan mekanisme ini, pengguna dapat mengendalikan LED ESP32 melalui tombol ON/OFF pada halaman web.

### Arsitektur Sistem
Sistem terdiri dari tiga komponen utama:
- Web Application. Antarmuka pengguna berbasis HTML, Tailwind CSS dan JavaScript.
- MQTT Broker. Mosquitto yang berjalan di Docker.
- Board ESP32. Sebagai perangkat IoT yang menerima pesan MQTT dan mengendalikan LED

### Konfigurasi 
| Parameter | Nilai |
|  ---       | ---  |
| Broker | Mosquitto |
| IP Address | `172.17.80.28` |
| Port MQTT TCP | `1883` |
| Port WebSocket Host | `9005` |
| Port WebSocket Container | `9001` |
| Protokol Web | `MQTT over WebSocket` |
| Topic | `test/led` |
| PIN | Default 2 |  


### CODE
```html

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Program ESP32</title>
    <link rel="stylesheet" href="dist/output.css">
</head>
<body class="min-h-screen bg-slate-100 flex items-center justify-center">

    <div class="w-full max-w-sm rounded-2xl bg-white p-8 shadow-lg text-center">
        <p>Client ID: <span id="idclient">-</span></p>
        <h1 class="text-2xl font-bold text-slate-800">
            ESP32 Control Panel
        </h1>

        <p id="status" class="mt-6 text-lg font-semibold text-red-500">
            DEVICE OFF
        </p>

        <button
            id="btnToggle"
            type="button"
            class="mt-6 w-full rounded-xl bg-green-600 px-6 py-4
                   text-lg font-bold text-white transition
                   hover:bg-green-700 active:scale-95">
            ON
        </button>

    </div>
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
    <script src="js/javascript.js"></script>
</body>
</html>
```
```javascript

const btnToggle = document.getElementById("btnToggle");
const status = document.getElementById("status");

let isOn = false;

// KONFIGURASI MQTT
const clientId = "Web-APP-" + Math.random().toString(16).substring(2, 8);
const host = "ws://172.17.80.28:9005";

const option = {
    keepalive: 60,
    clientId: clientId,
    protocolId: "MQTT",
    protocolVersion: 4,
    clean: false,
    reconnectPeriod: 1000,
    connectTimeout: 30000,
};

// KONEKSI MQTT
console.log("Menghubungkan ke broker MQTT...");

const client = mqtt.connect(host, option);

client.on("connect", () => {
    console.log("Terhubung ke broker. Client ID: " + clientId);

    document.getElementById("idclient").innerHTML = clientId;
});

client.on("reconnect", () => {
    console.log("Menghubungkan ulang...");
});

client.on("error", (error) => {
    console.error("MQTT Error:", error);
});

client.on("close", () => {
    console.log("Koneksi MQTT terputus");
});

// TOMBOL ON / OFF
btnToggle.addEventListener("click", function () {

    if (!client.connected) {
        console.log("MQTT belum terhubung!");
        return;
    }

    isOn = !isOn;

    const message = isOn ? "1" : "0";

    // Publish MQTT
    client.publish("test/led", message, { qos: 1 }, (error) => {
        if (error) {
            console.error("Gagal mengirim pesan:", error);
        } else {
            console.log("Topic: test/led");
            console.log("Payload: " + message);
        }
    });

    if (isOn) {
        btnToggle.innerHTML = "OFF";
        btnToggle.className = `
            mt-6 w-full rounded-xl bg-red-600 px-6 py-4
            text-lg font-bold text-white transition
            hover:bg-red-700 active:scale-95
        `;

        status.innerHTML = "DEVICE ON";
        status.className = "mt-6 text-lg font-semibold text-green-600";

    } else {
        btnToggle.innerHTML = "ON";
        btnToggle.className = `
            mt-6 w-full rounded-xl bg-green-600 px-6 py-4
            text-lg font-bold text-white transition
            hover:bg-green-700 active:scale-95
        `;

        status.innerHTML = "DEVICE OFF";
        status.className = "mt-6 text-lg font-semibold text-red-500";
    }

});
```
