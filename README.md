# alcohol-detection-ignition-lock-system
An Arduino-based vehicle safety system that prevents engine ignition when alcohol concentration exceeds a predefined threshold. The system also sends emergency/location alerts through a GSM module.

# 🚗 Alcohol Detection with Ignition Lock System

An IoT-based vehicle safety system that prevents a vehicle from starting when the driver's alcohol level exceeds a predefined threshold. The system uses an MQ-3 alcohol sensor with an Arduino Uno to detect alcohol concentration, automatically disables the ignition, and sends an emergency SMS with the vehicle's location using a GSM module.

---

## 📌 Features

- 🍺 Detects alcohol using the MQ-3 sensor
- 🔒 Automatically locks the vehicle ignition when alcohol exceeds the threshold
- 🚨 Activates a buzzer to alert nearby people
- 📟 Displays system status on an LCD display
- 📍 Sends the vehicle location via SMS using the SIM900A/SIM808 GSM module
- ⚡ Real-time alcohol monitoring before vehicle startup

---

## 🛠️ Hardware Components

- Arduino Uno
- MQ-3 Alcohol Sensor
- L298N Motor Driver
- SIM900A / SIM808 GSM Module
- 16x2 LCD Display
- Buzzer
- Jumper Wires
- Breadboard
- Power Supply

---

## 💻 Software Requirements

- Arduino IDE
- C++
- U8g2 Library
- SoftwareSerial Library
- DFRobot_SIM808 Library

---

## ⚙️ Working Principle

1. The MQ-3 sensor continuously detects alcohol concentration.
2. Arduino reads the sensor values.
3. If the alcohol level is below the threshold:
   - Vehicle ignition is enabled.
   - LCD displays a safe status.
4. If the alcohol level exceeds the threshold:
   - Ignition is disabled.
   - Buzzer is activated.
   - LCD displays a warning message.
   - GSM module sends an SMS containing the vehicle location.

---

## 🏗️ System Architecture

```
MQ-3 Sensor
      │
      ▼
Arduino Uno
      │
 ┌────┼──────────────┐
 ▼    ▼              ▼
LCD  Buzzer     GSM Module
      │              │
      ▼              ▼
Motor Driver     SMS Alert
      │
      ▼
Vehicle Ignition Lock
```

---

## 📂 Project Structure

```
Alcohol-Detection-Ignition-Lock-System/
│
├── Arduino_Code/
│   └── Alcohol_Detection.ino
│
├── docs/
│   └── Project_Presentation.pptx
│
├── images/
│   ├── hardware_setup.jpg
│   ├── circuit_diagram.png
│   ├── lcd_output.jpg
│   └── system_architecture.png
│
├── LICENSE
└── README.md
```

## 🎯 Applications

- Smart Vehicles
- Public Transport
- School Buses
- Commercial Fleets
- Industrial Vehicles

---

## 🚀 Future Enhancements

- Face Recognition for Driver Authentication
- Mobile Application Integration
- Cloud-Based Monitoring
- GPS Tracking
- IoT Dashboard
- Accident Detection
- Camera-Based Driver Monitoring

---

## 📚 Technologies Used

- Arduino Uno
- Embedded Systems
- IoT
- C++
- GSM Communication
- Alcohol Detection Sensor (MQ-3)

---

## 📄 Project Presentation

The complete project presentation is available in the `docs/` folder. :contentReference[oaicite:0]{index=0}

---

## 📜 License

This project is intended for educational and academic purposes.
