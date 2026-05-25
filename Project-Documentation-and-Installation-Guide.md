# Project Documentation & Installation Guide
A complete setup and usage guide for the multi‑node BLE sensor‑fusion robotic arm system.

---

# 1. Project Overview
This project implements a distributed, real‑time sensing and actuation platform combining:

- **ESP32‑CAM** for vision‑based tracking  
- **6‑DOF IMU** for motion/orientation sensing  
- **Two‑joint servo arm (MG996R)** for actuation via IK‑computed joint angles  
- **Zephyr‑based BLE nodes** for fusion, filtering, and control  
- **Web dashboard** for real‑time visualisation and control  

The system performs:

- Real‑time object tracking  
- Multi‑sensor fusion (camera + IMU)  
- Kalman filtering  
- Multi‑node Bluetooth + Wi‑Fi networking  
- Closed‑loop servo control  
- Interactive visualisation  

---

# 2. System Architecture

## Nodes
### **Camera Node (ESP32‑CAM)**
Performs object tracking and outputs centroid coordinates.

### **Base Node (Zephyr)**
Performs Kalman filtering, timestamp alignment, and fusion of camera + IMU data.

### **Servo Node (Zephyr)**
Converts fused coordinates into servo angles and actuates the arm.

---

## Networking
- **Bluetooth NUS** for Base ↔ Servo communication (low‑latency control)  
- **UART** for Camera ↔ Base communication  
- **Wi‑Fi** for dashboard visualisation  

---

# 3. Hardware Requirements

## Microcontrollers
- 2 × XIAO BLE nRF52840 Sense boards (Base + Servo)  
- 1 × ESP32‑CAM module  

## Sensors
- LSM6DSL 6‑DOF IMU (on XIAO Sense)

## Actuators
- MG996R servos (2‑joint arm)

## Other
- USB cables  
- 5–6 V servo power supply  
- Breadboard / wiring  

---

# 4. Software Requirements
- Zephyr RTOS (latest stable)  
- West + Zephyr SDK  
- Python 3.x (for dashboard + tooling)  
- ESP32 Arduino / ESP‑IDF toolchain  
- Browser for dashboard  

---

# 5. Installation Instructions

## 5.1. Clone the Repository
```bash
git clone <your-repo-url>
cd Final-Project
