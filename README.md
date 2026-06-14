# 🌍 Earthquake Detector Using Arduino UNO

## 📌 Project Overview

This project presents a real-time Earthquake Detection System developed using Arduino UNO and ADXL335 Accelerometer.

The system continuously monitors ground vibrations and detects abnormal seismic activity. When vibration exceeds a predefined threshold, the system immediately alerts users through:

* 16x2 LCD Display
* Active Buzzer Alarm

This project demonstrates the practical implementation of embedded systems for disaster warning applications.

---

## 🚀 Features

* Real-time vibration monitoring
* Earthquake detection using ADXL335
* LCD status indication
* Audible buzzer alert
* Automatic startup calibration
* Low-cost implementation
* Easy hardware setup

---

## 🛠 Hardware Components

| Component             | Quantity |
| --------------------- | -------- |
| Arduino UNO           | 1        |
| ADXL335 Accelerometer | 1        |
| LCD 16x2 I2C          | 1        |
| Active Buzzer         | 1        |
| Breadboard            | 1        |
| Jumper Wires          | Multiple |

---

## 🔌 Circuit Connections

### ADXL335

* X_OUT → A0
* Y_OUT → A1
* Z_OUT → A2
* VCC → 3.3V
* GND → GND

### LCD I2C

* SDA → A4
* SCL → A5
* VCC → 5V
* GND → GND

### Buzzer

* Positive → D8
* Negative → GND

---

## 📂 Project Structure

Code/
Documentation/
Circuit_Diagram/
Images/

---

## ⚙️ Software Requirements

* Arduino IDE
* LiquidCrystal_I2C Library
* Wire Library

---

## 📊 Working Principle

1. ADXL335 continuously measures acceleration.
2. Arduino reads X, Y and Z axis values.
3. Current values are compared with calibrated values.
4. If vibration exceeds threshold:

   * LCD displays earthquake warning.
   * Buzzer activates.
5. System returns to monitoring mode once vibration decreases.

---

## 🎯 Applications

* Home Safety Systems
* Educational Projects
* Disaster Management
* Structural Health Monitoring
* Earthquake Awareness Systems

---

## 👨‍💻 Author

Nara Pranay

B.Tech Electronics and Communication Engineering

Vignana Bharathi Institute of Technology

Hyderabad, India

---

## ⭐ Future Improvements

* IoT Integration
* SMS Alerts
* Cloud Monitoring
* Mobile Application
* Data Logging

---

## 📜 License

MIT License
