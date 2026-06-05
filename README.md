# Smart Home Monitoring System with ESP32

This project is an Internet of Things (IoT) environment monitoring system powered by an ESP32 and integrated with Home Assistant. It is designed to track temperature and humidity in real-time and control electrical appliances (such as lights or relays) via a local Wi-Fi network.

## Key Features
* **Real-time Monitoring**: Tracks temperature and humidity data using a DHT sensor.
* **Smart Switch Control**: Controls electrical loads (relays) wirelessly via Home Assistant.
* **Data Persistence**: Implements `restore_mode` to ensure device states are maintained even after power loss.
* **Native API Integration**: Provides fast and efficient communication with Home Assistant using the native ESPHome API protocol.

## Hardware Components
* **Microcontroller**: ESP32 DevKit v1
* **Sensor**: DHT11/DHT22 Temperature & Humidity Sensor
* **Actuator**: 5V Relay Module
* **Miscellaneous**: 5.7k Ohm pull-up resistors, breadboard, and jumper wires.

## Configuration Highlights
This project utilizes **ESPHome** for configuration, focusing on stability and efficiency:
* **Pin Selection**: Utilizes GPIO 18 and 21, which are general-purpose pins free from strapping constraints, ensuring stable booting.
* **Signal Integrity**: Employs a series-configured 5.7k Ohm pull-up resistor to optimize data transmission from the DHT sensor.

## How to Run
1. Clone this repository to your local machine:
```bash
   git clone https://github.com/hafidzsyifa77-lab/esp32-lamp-temperature-localhost-monitor.git