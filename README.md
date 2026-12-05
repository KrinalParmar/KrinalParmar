<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Krinal Parmar, Embedded Firmware Engineer" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/krinal-parmar-75a069249/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:krinal.nileshparmar@gmail.com"><img src="https://img.shields.io/badge/Email-30363d?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Ahmedabad,_India-30363d?style=flat-square" alt="Ahmedabad, India">
</p>

I build production firmware for connected IoT devices that run in the field: environmental monitors measuring air quality, noise and vibration.
My day-to-day work is on ESP32-S3 with ESP-IDF and FreeRTOS. That covers sensor drivers, connectivity, OTA updates,
and keeping everything stable on a microcontroller with a few hundred KB of RAM.

### The kind of system I work on

One firmware codebase that builds for several different boards. The code is closed-source; this is the simplified shape:

```mermaid
flowchart LR
    subgraph Build["Build time"]
        K["Board select<br/>Kconfig + CMake"]
    end
    subgraph HW["Drivers"]
        D["Sensor / display / input<br/>plugins over I²C · SPI · UART · Modbus RTU"]
    end
    subgraph Core["Core"]
        E(("Event bus"))
        A["App logic<br/>state machines"]
    end
    subgraph Net["Services"]
        S["MQTT/TLS · HTTP · BLE GATT<br/>Wi-Fi · LTE (PPP) · OTA"]
    end
    K --> D --> E <--> A
    E <--> S
```

### Highlights

- **Multi-board platform:** board-specific pins and drivers are picked at compile time. Drivers register themselves as plugins, so adding a board doesn't touch the core.
- **Connectivity stack:** MQTT over TLS, BLE GATT with BluFi provisioning, Wi-Fi and LTE fallback over PPP, and over-the-air updates.
- **Sensor integration:** PM, gas, CO₂, vibration and noise sensors, with per-unit calibration and Modbus RTU peripherals.
- **Field debugging:** heap fragmentation under TLS + BLE + Wi-Fi without PSRAM, I²C bus lock-ups, watchdog resets, and cellular attach failures.

### Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=c,cpp,cmake,python,bash,git,linux,vscode&theme=dark" alt="C, C++, CMake, Python, Bash, Git, Linux, VS Code">
</p>

`ESP-IDF` `FreeRTOS` `LVGL` `MQTT` `BLE / NimBLE` `lwIP` `Modbus RTU` `I²C` `SPI` `UART` `logic analyzer` `oscilloscope`

### Projects

| Project | Description | Stack |
|---|---|---|
| [CO₂ Monitor](https://github.com/KrinalParmar/ESP32-Based-Real-Time-CO2-Monitoring-System-with-On-Device-Display) | Standalone CO₂, temperature and humidity monitor with a touch UI | ESP32-S3 · SCD41 · LVGL |
