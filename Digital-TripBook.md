**Digital TripBook – Qt Quick Vehicle Trip Logger**

A **cross-platform vehicle trip logging** app built with **Qt 6 (QML + C++)**, featuring **live telemetry** integration, trip history tracking, and **real-time analytics**. Vehicle data is collected via the **Zenoh** communication protocol, processed on google cloud run, and stored in **InfluxDB Cloud** for continuous availability.

---

## Overview

Digital TripBook provides a seamless way to **log, visualize, and analyze vehicle trips**.  
It integrates real-time telemetry, persistent trip storage, and an intuitive mobile-ready UI.  

**Key Features:**
- Live vehicle telemetry integration via **Zenoh**
- Continuous data treatment via a **custom Google Cloud Run job**
- Automatic trip detection & history logging
- Interactive analytics with **charts** and **statistics**
- Local caching for offline access using **SQLite**

---

## ⚡ Technical Highlights

- **Framework:** Qt 6 (QML + C++)
- **Cross-Platform Targets:** Windows, macOS, Linux, Android, Android Automotive OS, iOS
- **Backend:**  
  - **Zenoh** → vehicle data acquisition  
  - **InfluxDB Cloud** → persistent storage  
  - **Google Cloud Run** → continuous data treatment job
- **Local Storage:** SQLite database for offline mode
- **UI/UX:**
  - Mobile-ready, responsive layouts
  - Centralized dark/light theme system
  - Smooth animations via QML **StackView**
- **Security:** SSL/TLS connections, Android-compatible cert handling
- **Build System:** Modern **CMake** + organized QML modules

---

## 📂 Repository Structure

```bash
DigitalTripBook/
├── CMakeLists.txt            # Root CMake build configuration
├── src/                      # Core C++ backend & controllers
│   ├── influx/               # InfluxDB client implementation
│   ├── zenoh/                # Zenoh data acquisition layer
│   ├── storage/              # SQLite local DB persistence
│   └── utils/                # Shared utilities & helpers
├── qml/                      # QML UI components & views
│   ├── components/           # Custom reusable UI components
│   ├── screens/              # Screens: Home, Trips, Statistics, etc.
│   ├── themes/               # Centralized theming (light/dark)
│   └── navigation/           # StackView navigation handling
├── assets/                   # Icons, images, fonts, resources
├── DataTreatment/            # Data transformation logic prototype
│   ├── Dockerfile            # Cloud Run container definition
│   ├── scripts/              # Continuous data processing scripts
│   └── README.md             # Docs for InfluxDB data treatment pipeline
├── docs/                     # Project documentation
│   ├── GETTING_STARTED.md
│   ├── ARCHITECTURE.md
│   ├── UI_OVERVIEW.md
│   ├── TELEMETRY.md
│   └── ANDROID_BUILD.md
└── README.md                 # Project entry-point documentation
