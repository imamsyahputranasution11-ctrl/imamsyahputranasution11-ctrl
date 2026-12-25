<p align="center">
  <img src="assets/github-banner.png" width="100%" alt="Imam Syahputra Nasution — Electrical Engineering: Embedded Systems, IoT, Automation & Machine Learning">
</p>

<p align="center">
  <b>From sensor signal to intelligent control.</b>
</p>

<p align="center">
  <a href="#featured-projects"><img src="https://img.shields.io/badge/01-Projects-0F1B2E?style=flat-square&labelColor=22D3EE" alt="Projects"></a>
  <a href="#current-build"><img src="https://img.shields.io/badge/02-Current_Build-0F1B2E?style=flat-square&labelColor=2F81F7" alt="Current Build"></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/03-Tech_Stack-0F1B2E?style=flat-square&labelColor=22D3EE" alt="Tech Stack"></a>
  <a href="#activity"><img src="https://img.shields.io/badge/04-Activity-0F1B2E?style=flat-square&labelColor=2F81F7" alt="Activity"></a>
</p>

<p align="center">
  Electrical Engineering student at <b>Universitas Malikussaleh</b>, Indonesia — focused on systems where hardware, firmware, and edge intelligence meet: from microcontroller circuits and PLC automation to sensor-level machine learning.
</p>

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>ESP32 IR RGB Controller</h3>
      <p>Infrared remote control for an RGB LED featuring individual color selection, off control, and a non-blocking automatic RGB cycle mode.</p>
      <p>
        <img src="https://img.shields.io/badge/ESP32-0D1117?style=flat-square&logo=espressif&logoColor=22D3EE" alt="ESP32">
        <img src="https://img.shields.io/badge/C%2B%2B-0D1117?style=flat-square&logo=cplusplus&logoColor=22D3EE" alt="C++">
        <img src="https://img.shields.io/badge/IRremote-0D1117?style=flat-square" alt="IRremote">
      </p>
      <a href="https://github.com/imamsyahputranasution11-ctrl/ESP32-IR-RGB-Controller">
        <img src="https://img.shields.io/badge/View_Repository_%E2%86%92-0F1B2E?style=flat-square&logo=github&logoColor=22D3EE" alt="View ESP32 IR RGB Controller">
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>ATmega328P Minimum System</h3>
      <p>Microcontroller schematic design and AVR firmware simulation in Proteus 8 Professional — a reusable hardware foundation for embedded control labs.</p>
      <p>
        <img src="https://img.shields.io/badge/ATmega328P-0D1117?style=flat-square&logo=arduino&logoColor=22D3EE" alt="ATmega328P">
        <img src="https://img.shields.io/badge/AVR-0D1117?style=flat-square" alt="AVR">
        <img src="https://img.shields.io/badge/Proteus_8-0D1117?style=flat-square" alt="Proteus 8">
      </p>
      <a href="https://github.com/imamsyahputranasution11-ctrl/proteus-microcontroller-project">
        <img src="https://img.shields.io/badge/View_Repository_%E2%86%92-0F1B2E?style=flat-square&logo=github&logoColor=22D3EE" alt="View Proteus Microcontroller Projects">
      </a>
    </td>
  </tr>
</table>

---

## Current Build

**Automatic Irrigation System Using Machine Learning** — reading field conditions with an ESP32 sensor node and classifying irrigation decisions locally with a Random Forest model on a set-top box (STB) edge device.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#0D1117', 'primaryColor': '#0F1B2E', 'primaryTextColor': '#F4F8FF', 'primaryBorderColor': '#22D3EE', 'lineColor': '#2F81F7', 'secondaryColor': '#0A111E', 'tertiaryColor': '#0D1117'}}}%%
flowchart LR
    S["Soil Moisture · Temp · Humidity"] --> E["ESP32<br>Sensor Node"]
    E --> B["STB Edge Device<br>Random Forest"]
    B --> C["Relay / Pump<br>Control"]
    C --> P["Water Pump"]
```

<p>
  <img src="https://img.shields.io/badge/Status-In_Progress-0F1B2E?style=flat-square&labelColor=22D3EE" alt="Status: In Progress">
  <img src="https://img.shields.io/badge/ESP32-0D1117?style=flat-square&logo=espressif&logoColor=22D3EE" alt="ESP32">
  <img src="https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=22D3EE" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=22D3EE" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Edge_Computing-0D1117?style=flat-square" alt="Edge Computing">
</p>

> **Upcoming roadmap:** **Industrial Automation** (`PLC` · `CX-Programmer` · `Factory I/O`) and **PCB Design** (`KiCad` · `Autodesk Fusion Electronics`).

---

## Tech Stack

| Domain | Technologies |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=22D3EE) ![C](https://img.shields.io/badge/C-0D1117?style=flat-square&logo=c&logoColor=22D3EE) ![C++](https://img.shields.io/badge/C%2B%2B-0D1117?style=flat-square&logo=cplusplus&logoColor=22D3EE) ![Arduino](https://img.shields.io/badge/Arduino-0D1117?style=flat-square&logo=arduino&logoColor=22D3EE) |
| **Embedded & OS** | ![ESP32](https://img.shields.io/badge/ESP32-0D1117?style=flat-square&logo=espressif&logoColor=22D3EE) ![ATmega328P](https://img.shields.io/badge/ATmega328P-0D1117?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-0D1117?style=flat-square&logo=linux&logoColor=22D3EE) ![Armbian](https://img.shields.io/badge/Armbian-0D1117?style=flat-square) |
| **Automation** | ![PLC](https://img.shields.io/badge/PLC-0D1117?style=flat-square) ![CX-Programmer](https://img.shields.io/badge/CX--Programmer-0D1117?style=flat-square) ![Factory I/O](https://img.shields.io/badge/Factory_I%2FO-0D1117?style=flat-square) |
| **ML & Vision** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=22D3EE) ![Random Forest](https://img.shields.io/badge/Random_Forest-0D1117?style=flat-square) ![Computer Vision](https://img.shields.io/badge/Computer_Vision-0D1117?style=flat-square) |
| **EDA & PCB** | ![KiCad](https://img.shields.io/badge/KiCad-0D1117?style=flat-square&logo=kicad&logoColor=22D3EE) ![Proteus](https://img.shields.io/badge/Proteus-0D1117?style=flat-square) ![EasyEDA](https://img.shields.io/badge/EasyEDA-0D1117?style=flat-square) ![Fusion Electronics](https://img.shields.io/badge/Fusion_Electronics-0D1117?style=flat-square) |
| **Tools** | ![VS Code](https://img.shields.io/badge/VS_Code-0D1117?style=flat-square) ![Git](https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=22D3EE) ![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=flat-square&logo=github&logoColor=22D3EE) ![MATLAB](https://img.shields.io/badge/MATLAB-0D1117?style=flat-square) |

---

## Activity

<p align="center">
  <img src="profile-summary-card-output/github_dark/0-profile-details.svg" width="100%" alt="GitHub profile summary and contributions">
</p>

---

<p align="center">
  <a href="https://github.com/imamsyahputranasution11-ctrl"><img src="https://img.shields.io/badge/GitHub-%40imamsyahputranasution11--ctrl-0D1117?style=flat-square&logo=github&logoColor=22D3EE&labelColor=0F1B2E" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/Location-Indonesia-0F1B2E?style=flat-square&labelColor=2F81F7" alt="Indonesia">
</p>
