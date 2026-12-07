# IoT Smart Store: Fridge Monitoring and RFID Self-Checkout

A Vanier College IoT final project. A Raspberry Pi runs a small smart store: it watches the temperature of the store's fridges, warns staff by email and turns on a cooling fan when they reply, and runs an RFID self-checkout kiosk with memberships and loyalty points. Customers and admins use a React web app.

## Features

- **Fridge monitoring:** ESP32 boards read DHT11 sensors (Fridges 1 and 2) and a Minew MSP01 Bluetooth sensor (Fridge 3) and send the readings to the Pi over MQTT.
- **Alerts and fan control:** when a fridge goes over its maximum temperature, an alert email is sent. Replying **YES** turns on the fan (a DC motor). It turns off by itself once the fridge cools down.
- **RFID self-checkout:** tagged products are scanned into a cart at the kiosk, paid for, and a receipt is emailed.
- **Stock receiving:** admins scan RFID tags to add new stock.
- **Customer accounts:** membership cards, loyalty points, tiers, rewards and purchase history.
- **Admin dashboards:** live fridge data and alerts, inventory, user roles, and sales, inventory and customer reports with PDF export.
- English/French interface and light/dark themes.

## Folder Structure

```
IoT_Final_Project/
├── README.md
└── src/
    ├── backend/                 Python server (runs on the Raspberry Pi)
    │   ├── main.py              REST API server (port 5050), starts everything else
    │   ├── requirements.txt     Python libraries
    │   ├── models/              Database access, one file per table
    │   ├── controllers/         Logic for each part of the API
    │   ├── services/            MQTT monitor, email, RFID, self-checkout, GPIO
    │   ├── mqtt_arduino_code/   ESP32 firmware (.ino) and MSP01 setup guide
    │   └── bleCode/             Node.js BLE listener (reference)
    ├── database/
    │   ├── readable.sql         Table definitions (schema)
    │   ├── init_database.sql    Starting data (categories, products, fridges)
    │   ├── reset_database.py    Rebuilds iot.db from the two SQL files
    │   └── iot.db               SQLite database with demo data
    └── frontend/                React + Vite web app
        ├── src/pages/           One file per page
        ├── src/components/      Reusable parts (charts, gauges, cards)
        └── src/utils/           API helpers, translations, PDF export
```

## Hardware

Raspberry Pi, 2 × ESP32, DHT11 sensors, Minew MSP01 BLE sensor, USB UHF RFID reader and tags, L293D motor driver, DC motor, LEDs, buzzer, T-Cobbler and breadboard.

| Part                               | Connection                           |
| ---------------------------------- | ------------------------------------ |
| DHT11 data                         | ESP32 GPIO 14                        |
| L293D Enable 1 / Input 1 / Input 2 | Pi GPIO 22 / 27 / 17 (BCM)           |
| Blue LED                           | Pi GPIO 26                           |
| Red LED + buzzer                   | Pi GPIO 21                           |
| RFID reader                        | Pi USB (`/dev/ttyUSB0`, 115200 baud) |

## Installation

### 1. Raspberry Pi and MQTT broker

```bash
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
git clone https://github.com/SR-Delightfully/IoT_Final_Project.git
cd IoT_Final_Project/src/backend
pip3 install -r requirements.txt --break-system-packages
```

### 2. Email settings

1. Create a Gmail App Password (Google Account → Security → 2-Step Verification → App passwords).
2. Copy `src/backend/services/email_credentials.example.py` to `email_credentials.py` in the same folder and fill in the address and App Password. This file is ignored by Git, so never commit it.
3. In `src/backend/services/mqttProj.py`, put the addresses allowed to reply YES in `ALERT_EMAILS`.

### 3. ESP32 boards

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and add the ESP32 boards. In File → Preferences, add `https://espressif.github.io/arduino-esp32/package_esp32_index.json`, then install **esp32** in the Boards Manager.
2. Install these libraries from the Library Manager: **PubSubClient**, **DHT sensor library**, **Adafruit Unified Sensor** and **NimBLE-Arduino**.
3. Open `src/backend/mqtt_arduino_code/mqtt_arduino.ino`, fill in `ssid`, `password` and `mqtt_server` (the Pi's IP address), then upload it.
4. For Fridge 3, set up the MSP01 sensor using `MSP01_SETUP.md`, then upload `mqtt_arduinoBle.ino` to the second ESP32.

### 4. Frontend

Requires [Node.js](https://nodejs.org) (LTS).

```bash
cd src/frontend
npm install
```

In `src/frontend/.env`, set `VITE_API_URL` to the backend address. Use `http://localhost:5050`, or the Pi's IP address if the web app runs on another computer.

## Usage

Start the backend. It also starts the MQTT monitor and the RFID reader:

```bash
cd src/backend
python3 main.py
```

In a second terminal, start the web app:

```bash
cd src/frontend
npm run dev
```

Then open the address Vite prints, usually http://localhost:5173.

- **Customers:** register, log in, browse `/products`, and check points and purchases under `/customer`.
- **Kiosk:** open `/self-checkout`, place tagged items by the RFID reader, and pay.
- **Admins:** `/dashboard` for fridges, inventory, reports and user roles.
- **Test MQTT without sensors:** run `mosquitto_pub -h localhost -t fridge/1/temperature -m 30`. This is over the limit, so an alert email is sent.
- **Reset the database:** run `python3 src/database/reset_database.py`.

## Team

| Member                | Contribution                                                                            |
| --------------------- | --------------------------------------------------------------------------------------- |
| Lucas Coveyduck       | Account, dashboard, products and user-role pages, DC motor control, membership card, QA |
| Sabrina Robinson      | Project setup, frontend structure, database design, self-checkout page, loyalty ranking |
| Waleed Muhammad Nazam | Backend API, MQTT temperature monitoring, checkout logic, login sessions, reports       |
| Ehsan Hussain         | Email alert system, ESP32 MQTT code, BLE sensor (MSP01) integration                     |
