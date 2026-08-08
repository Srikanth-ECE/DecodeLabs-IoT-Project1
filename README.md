# Smart Environmental Monitor

## Decode Labs - IoT Internship Project 1

This project is part of my Internet of Things (IoT) Internship at Decode Labs.

### Project Objective

Build a smart environmental monitor using an ESP32 and DHT22 sensor to measure temperature and humidity.

### Components Used

- ESP32
- DHT22 Temperature & Humidity Sensor
- 16x2 I2C LCD

### DHT22 Connections

| DHT22 | ESP32 |
|---|---|
| VCC | 3.3V |
| SDA | GPIO 4 |
| GND | GND |
| NC | Not Connected |

### I2C LCD Connections

| LCD | ESP32 |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### Features

- Reads temperature
- Reads humidity
- Displays readings on I2C LCD
- Displays readings on Serial Monitor
- Updates sensor readings every 2 seconds
- Uses millis() for timing

### Internship

**Organization:** Decode Labs  
**Role:** IoT Intern  
**Project:** Project 1 - Smart Environmental Monitor