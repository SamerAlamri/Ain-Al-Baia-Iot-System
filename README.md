# Ain Al-Baia (عين البيئة) — Smart Environmental Monitoring Station

> IoT team project · Technical College at Dammam · 2026

A compact smart weather station built around a Raspberry Pi. A DHT22 sensor measures temperature and humidity, a camera module captures the sky conditions, and a Python program processes the readings and displays them to the user, making local climate conditions easy to monitor.

> **Before publishing:** search this file for `TODO` and fill in or delete every item.

---

## Overview

The goal of the project was to build a small, low-cost environmental monitoring station that:

- Reads **temperature** and **humidity** from a DHT22 sensor.
- Captures images of the sky with a **camera module** to help analyze weather conditions such as fog.
- Processes the data in **Python** and presents it through a simple user interface on the Raspberry Pi display.

The sensor and camera are connected directly to the Raspberry Pi, which reads and processes the data and sends it over the local Wi-Fi network to a computer, where it is displayed to the user.

## Hardware

| Component | Purpose |
|---|---|
| Raspberry Pi 4 Model B | Main computer: reads sensors, processes data, runs the interface |
| microSD card (32 GB) | Operating system and project files |
| Power supply (solar panel considered as an alternative) | Powers the station |
| DHT22 sensor | Temperature and humidity readings |
| Raspberry Pi camera module + flex cable | Captures images of sky conditions |
| 10 kΩ resistor | Keeps the sensor's data signal stable |
| Jumper wires and small breadboard(s) | Connecting the sensor to the Raspberry Pi GPIO pins |
| 4" Raspberry Pi touch display | Showing the results to the user |
| Enclosure box + internal mounting plate | Housing and fixing the Raspberry Pi |
| Cooling fan | Keeping the Raspberry Pi cool inside the enclosure |

## How it works

1. The **DHT22 sensor** senses humidity and temperature and converts them into electrical signals.
2. The signals travel through the wires to the Raspberry Pi **GPIO pins**.
3. A **Python program** on the Raspberry Pi reads the signals and translates them into human-readable values (for example, temperature in °C).
4. The camera module captures an image of the sky conditions.
5. The program sends the data over the local Wi-Fi network (the Raspberry Pi and the computer are on the same network) to the computer.
6. The computer displays the values (and the image) to the user in a clear visual form on the screen.

TODO: name the exact method used to send the data (for example, sockets, MQTT, or a small web server).

If the sensor does not return a valid reading, the program waits and tries again.

## Software

- Raspberry Pi OS, with Python 3 (developed in the Thonny IDE)
- Tkinter for the user interface
- TODO: list the exact libraries used (for example, the DHT sensor library and Pillow if you used it to draw the readings on the image)

## Photos

| | |
|---|---|
| ![Raspberry Pi 4 with camera cable](images/raspberry-pi-4-camera-connection.jpg) | ![Camera module](images/camera-module.jpg) |
| ![DHT22 sensor](images/dht22-sensor.jpg) | ![Running prototype](images/running-prototype.jpg) |

## My contribution

This was a four-member team project, and I led the technical implementation end to end:

- Assembled and wired the hardware: DHT22 sensor (with a 10 kΩ resistor) on the Raspberry Pi GPIO pins, and the camera module through the flex cable.
- Set up and configured the Raspberry Pi system.
- Wrote the Python software that reads the sensor, processes the values, sends them over the network, and displays them to the user.
- Tested the prototype and troubleshot hardware, system, and connectivity issues.
- TODO: add 1–2 specific details you remember (for example, how often the sensor is read, what the interface shows, what you did when readings failed).

## Results

- TODO: add a screenshot of the interface, a sample reading, or a short description of what the final prototype did when you demonstrated it.

## Repository structure

```
ain-al-baia-iot-system/
├── README.md
├── images/          # photos of the hardware and prototype
├── src/             # TODO: add the Python code here
└── docs/            # TODO: optional: project proposal / final report (PDF)
```

## Ideas for future work

- Power the station with a solar panel for outdoor use.
- Log readings over time and plot them.
- Analyze the captured sky images automatically to detect fog.
