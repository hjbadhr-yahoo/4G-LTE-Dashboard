# 📡 4G LTE Smart Dashboard — ESP32-S3 A7670E

<div align="center">

![4G Dashboard](https://img.shields.io/badge/4G%20LTE-Smart%20Dashboard-ff0055?style=for-the-badge&logo=espressif)
![Author](https://img.shields.io/badge/Author-Harsh%20Jangra-ff6600?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-ESP32--S3%20%7C%20A7670E-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

### Designed & Developed by **Harsh Jangra**
#### Electronics & IoT Engineer | Punjab, India

</div>

---

## 👨‍💻 Author

| | |
|---|---|
| **Name** | **Harsh Jangra** |
| **GitHub** | [@hjbadhr-yahoo](https://github.com/hjbadhr-yahoo) |
| **Location** | Gharuan, Punjab, India |
| **Specialization** | Embedded Systems, GSM/4G, ESP32, Real-time Audio, Web Dashboards |

> ⚠️ This project was fully designed and developed by **Harsh Jangra**. Please credit the author if you use or modify this project.

---

## 📖 Project Overview

A mobile-phone-like smart tool built on the **Waveshare ESP32-S3 A7670E 4G LTE board**. It provides a full web dashboard for making calls, sending SMS, monitoring signal strength, and a real-time voice changer — all from your browser.

### ✨ Key Features

- 📞 **Make & Receive Calls** via web dashboard
- 💬 **Send & Receive SMS** from browser interface
- 📶 **Real-time Signal Monitoring** (RSSI, network operator)
- 🎙️ **Female Voice Changer** for live GSM calls
- 🌐 **Web-based Control Panel** — no app needed
- 📊 **AT Command Console** for advanced modem control
- 🔔 **Call & SMS Notifications** in dashboard

---

## 🛠️ Hardware Components

| Component | Specification |
|-----------|--------------|
| Main Board | Waveshare ESP32-S3 A7670E |
| Modem | SIMCom A7670E (4G LTE Cat-1) |
| Microcontroller | ESP32-S3 (dual-core 240MHz) |
| SIM Card | Standard nano SIM (any 4G operator) |
| Audio | Built-in microphone & speaker support |
| Connectivity | WiFi + 4G LTE |

---

## 📁 Project Structure

```
4G-LTE-Dashboard/
├── src/
│   └── main/
│       └── main.ino            # Main ESP32-S3 firmware
├── diagrams/
│   ├── circuit_diagram.png     # Board pinout & connections
│   └── system_architecture.png # System block diagram
├── docs/
│   └── project_report.pdf      # Full project documentation
├── README.md
└── LICENSE
```

---

## ⚙️ System Architecture

```
[SIM Card (4G Network)]
        |
[A7670E Modem] ←──UART──► [ESP32-S3]
                                |
                         [WiFi Access Point]
                                |
                      [Web Dashboard (Browser)]
                         |          |
                    [Calls]      [SMS]
                         |
                  [Voice Changer]
                  (Real-time DSP)
```

---

## 🌐 Web Dashboard Features

- 📞 **Dial pad** — make calls directly from browser
- 💬 **SMS inbox & composer**
- 📶 **Signal strength meter** (live updates)
- 🔊 **Voice changer toggle** (normal / female)
- 📟 **AT command terminal** for modem debugging
- 📋 **Call logs & SMS history**
- 📱 Mobile-responsive design

---

## 🎙️ Voice Changer

Real-time voice processing implemented using DSP on ESP32-S3:
- Pitch shifting algorithm
- Female voice effect
- Low latency processing
- Toggleable from web dashboard

---

## 📦 Libraries Required

```
- HardwareSerial (built-in)
- ESPAsyncWebServer
- AsyncTCP
- ArduinoJson
- WiFi (built-in)
```

---

## 🚀 Setup & Installation

1. Clone this repository
```bash
git clone https://github.com/hjbadhr-yahoo/4G-LTE-Dashboard.git
```

2. Insert a 4G SIM card into the A7670E board
3. Open `main.ino` in Arduino IDE
4. Select board: **ESP32S3 Dev Module**
5. Configure WiFi SSID/Password in the code
6. Upload firmware
7. Connect to ESP32's WiFi hotspot
8. Open browser → `192.168.4.1`

---

## 📋 AT Commands Used

| Command | Function |
|---------|----------|
| `AT` | Check modem alive |
| `ATD<number>;` | Make a call |
| `ATH` | Hang up call |
| `AT+CMGS` | Send SMS |
| `AT+CSQ` | Signal quality |
| `AT+CREG?` | Network registration |

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

**Created by Harsh Jangra** — Feel free to use, modify, and share with proper credit.

---

<div align="center">

**⭐ If this project helped you, please give it a star! ⭐**

Made with ❤️ by **Harsh Jangra** | Punjab, India

</div>
