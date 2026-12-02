# 🐾 Animora — Collier intelligent pour animaux

> Surveillez la santé et la position de votre animal en temps réel grâce à l'IoT.

![ESP32](https://img.shields.io/badge/ESP32-Embedded-0081A7?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-00AFB9?style=flat-square)
![Node-RED](https://img.shields.io/badge/Node--RED-Dashboard-F07167?style=flat-square)
![Android](https://img.shields.io/badge/Android-Java-0081A7?style=flat-square)

Projet réalisé dans le cadre du module **IoT** — ISET Charguia, année universitaire 2026/2027.

---

## 📖 Présentation

**Animora** est un système IoT composé d'un collier connecté pour animaux domestiques et d'une application mobile. Le collier mesure le **rythme cardiaque**, la **température corporelle** et la **position GPS** de l'animal, puis envoie ces données via **MQTT** vers un dashboard Node-RED et une application Android.

## ✨ Fonctionnalités

- ❤️ Mesure du rythme cardiaque (Pulse Sensor)
- 🌡️ Mesure de la température (LM35)
- 📍 Localisation GPS en temps réel (NEO-6M)
- 📡 Transmission sans fil WiFi + MQTT (publication toutes les 2 secondes)
- 📊 Dashboard temps réel avec Node-RED
- 📱 Application Android (Java) avec chatbot d'assistance intégré

## 🏗️ Architecture

```
Capteurs ──► ESP32 ──WiFi──► Broker MQTT (Mosquitto) ──► Node-RED (Dashboard)
                                       │
                                       └──────────────► Application Android
```

## 🔧 Matériel utilisé

| Composant | Rôle | Branchement ESP32 |
|---|---|---|
| ESP32 DevKit | Microcontrôleur + WiFi | — |
| Pulse Sensor | Rythme cardiaque | GPIO34 (ADC) |
| LM35 | Température | GPIO35 (alim. 5 V) |
| GPS NEO-6M | Position | TX → GPIO16, RX → GPIO17 (UART2) |

## 💻 Logiciels et technologies

- **Arduino IDE** — programmation de l'ESP32
- **Mosquitto** — broker MQTT
- **Node-RED** + Node-RED Dashboard — visualisation
- **Android Studio** (Java) — application mobile

## 📨 Topics MQTT

| Topic | Contenu |
|---|---|
| `animora/heartbeat` | Rythme cardiaque (BPM) |
| `animora/temperature` | Température (°C) |
| `animora/gps` | Position GPS (JSON : latitude, longitude) |

## 🚀 Installation

### 1. Broker MQTT

Installer Mosquitto sur le PC puis le démarrer :

```bash
mosquitto -v
```

### 2. Code ESP32

1. Ouvrir le fichier `.ino` dans Arduino IDE.
2. Installer les bibliothèques nécessaires (WiFi, PubSubClient, TinyGPS++, …).
3. Modifier les paramètres de connexion :

```cpp
const char* ssid        = "VOTRE_WIFI";
const char* password    = "VOTRE_MOT_DE_PASSE";
const char* mqtt_server = "ADRESSE_IP_DU_PC";
```

4. Téléverser le code sur l'ESP32.

### 3. Dashboard Node-RED

1. Lancer Node-RED : `node-red`
2. Importer le flow `flows.json` (onglet `tab_animora`).
3. Ouvrir le dashboard : <http://localhost:1880/ui>

### 4. Application Android

Ouvrir le dossier `android/` dans Android Studio, configurer l'adresse du broker, puis lancer l'application sur un téléphone ou un émulateur.

## 📁 Structure du dépôt

```
Animora/
├── esp32/          # Code Arduino de l'ESP32
├── node-red/       # Flow Node-RED (flows.json)
├── android/        # Application Android (Java)
├── docs/           # Cahier des charges, présentation, schémas
├── images/         # Photos du montage, captures du dashboard
└── README.md
```

## 📸 Aperçu

> Ajouter ici les photos du montage et les captures du dashboard :
>
> `![Montage](images/montage.jpg)`
> `![Dashboard](images/dashboard.png)`

## 🔮 Améliorations futures

- Détection de mouvements anormaux (accéléromètre MPU-6050)
- Module GSM/GPRS pour fonctionner sans WiFi
- Alimentation par batterie LiPo avec gestion de charge
- Alertes en cas de rythme cardiaque ou température anormaux

## 👩‍💻 Équipe

- **Eya Ben Azzouz**
- **Imen Cherif**

Encadrement : ISET Charguia — Licence Technologie de l'Informatique, Systèmes Embarqués et Mobiles.

## 📄 Licence

Projet académique — libre d'utilisation à des fins éducatives.
