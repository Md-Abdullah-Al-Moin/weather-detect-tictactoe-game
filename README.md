# 🌦️ Weather Application & 🎮 Multiplayer Tic-Tac-Toe Game

*A Java-Based Dual Application Featuring Real-Time Weather Data & Networked Multiplayer Gameplay*

<p align="center">
  <img src="https://img.shields.io/badge/Language-Java-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/GUI-Swing-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Networking-Sockets-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge">
</p>

---

## 📘 Overview

This repository contains **two fully functional Java applications** demonstrating API integration, GUI development, networking, and real-time interactivity:

1. **Weather Application** – Fetches and displays up-to-date weather information using the OpenWeatherMap API.
2. **Multiplayer Tic-Tac-Toe Game** – Allows two players to play via a network using Java Sockets.

Both projects highlight strong fundamentals in **Java OOP, GUI, networking, event-driven programming, and real-time data processing**.

---

## 📑 Table of Contents

* [Features](#-features)
* [Flowcharts](#-flowcharts)
* [Demo Preview](#-demo-preview)
* [Tools & Technologies](#-tools--technologies)
* [Project Structure](#-project-structure)
* [Installation & Setup](#-installation--setup)
* [How to Use](#-how-to-use)
* [Implementation Details](#-implementation-details)
* [Results & Performance](#-results--performance)
* [Limitations](#-limitations)
* [Future Improvements](#-future-improvements)
* [Authors](#-authors)
* [License](#-license)

---

## 🚀 Features

### 🌦️ Weather Application

* Fetches real-time weather data
* Displays temperature, humidity, conditions
* Error handling for invalid inputs & network failures
* Simple and user-friendly GUI

### 🎮 Multiplayer Tic-Tac-Toe

* Real-time 2-player networked gameplay
* Client-server architecture using sockets
* Move validation & game state synchronization
* Winner and draw detection
* Smooth GUI-based experience

---

## 🗂️ Flowcharts

### Weather Application

![Weather Flowchart](https://drive.google.com/uc?export=view\&id=1_GBk2Z52QvTSyHdJncZ-4A-sGOa-TFX8)

### Tic-Tac-Toe Game

![TicTacToe Flowchart](https://drive.google.com/uc?export=view\&id=1XAXYBNZgR_dYYRRZ9BOo5d1ZDi-gojEJ)

---

## 📸 Demo Preview

### Weather App

![Weather Screenshot](https://drive.google.com/uc?export=view\&id=1Konf8B9c2OYEwjBYt916R_3385wZTSMZ)

### Multiplayer Tic-Tac-Toe

![TicTacToe Screenshot](https://drive.google.com/uc?export=view\&id=1DZ97gLk6NBJNiViifWVl8E6TmJK1uuoN)

### Winner Screen

![Winner](https://drive.google.com/uc?export=view\&id=1lk-YGs3sP_eIDopmMUvtiGWORdBOTPav)

---

## 🛠️ Tools & Technologies

| Area       | Technology     |
| ---------- | -------------- |
| Language   | Java           |
| GUI        | Swing          |
| Networking | Java Sockets   |
| API        | OpenWeatherMap |
| IDE        | NetBeans       |

---

## 📁 Project Structure

```
project/
├─ WeatherApp/
│  ├─ Main.java
│  ├─ WeatherGUI.java
│  └─ APIHandler.java
├─ TicTacToeGame/
│  ├─ Server.java
│  ├─ Client.java
│  └─ GameGUI.java
├─ resources/
│  └─ images/
└─ README.md
```

---

## 📚 Installation & Setup

### Prerequisites

* Java JDK installed
* Active internet connection (for weather API)
* OpenWeatherMap API key

### Steps

```bash
git clone <repository-url>
```

1. Open the project in NetBeans/Eclipse/IntelliJ.
2. Insert your API key inside `APIHandler.java`.
3. Run:

```bash
java Main.java         # Weather Application
java Server.java       # Start TicTacToe Server
java Client.java       # Start TicTacToe Client
```

---

## 🧠 How to Use

### Weather Application

1. Enter a city name
2. Click **Fetch Weather**
3. View temperature, humidity, and conditions

### Tic-Tac-Toe

1. Start `Server.java`
2. Run two instances of `Client.java`
3. Players take turns
4. Automatic winner/draw notification

---

## 🔧 Implementation Details

### Weather App

* Uses `HttpURLConnection` for API requests
* JSON parsing for weather extraction
* GUI event-based display updates

### Tic-Tac-Toe

* Server controls game state
* Clients send/receive moves
* Synchronized board updates
* Event-driven GUI handling

---

## 📊 Results & Performance

* Weather data fetched accurately & efficiently
* Smooth gameplay between two connected clients
* Tested for invalid inputs & network issues
* Clean, responsive GUI

---

## ⚠️ Limitations

### Weather App

* Basic weather fields only
* Requires internet/API uptime

### Tic-Tac-Toe

* Only supports two players
* Server must restart for new sessions

---

## 🌟 Future Improvements

### Weather App

* Weather graphs
* Multi-day forecasts
* Better error messages

### Tic-Tac-Toe

* AI opponent
* Multi-room support
* Reconnection feature

---

## 👨‍💻 Authors

* **Md. Zehadul Islam** — Developer
* **Md. Abdullah Al Moin** — Contributor

---

## 📄 License

This project is licensed under the **MIT License**.
See the **LICENSE** file for details.
