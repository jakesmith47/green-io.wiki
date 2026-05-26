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
- 3 × XIAO BLE nRF52840 Sense boards (Base + Servo + Tracked)  
- 1 × ESP32‑CAM module  

## Sensors
- LSM6DSL 6‑DOF IMU (on XIAO Sense)

## Actuators
- MG996R servos (2‑joint arm)

## 3D Printed Components

- [Project Base.stl](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/Project_Base_1x.stl)
- [Buck Converters Mount.stp](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/buck_converters_mount.stp)
- [Camera Stand.stp](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/camera_stand.stp)
- [Camera Cover with Flash.stp](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/CameraCover_withFlash.stp)
- [Tracking Circle.stp](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/tracking-circle-v2.stp)
- [Project Humerus.stl](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/Project_Humerus_1x.stl)
- [Project Radius.stl](https://raw.githubusercontent.com/jakesmith47/green-io/main/parts/Project_Radius_1x.stl)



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
git clone git@csse4011-gitea.zones.eait.uq.edu.au:s4743459/Final-Project.git
cd Final-Project
```

## 5.2. Install Zephyr SDK
Ensure Zephyr SDK + toolchains are installed and available in PATH.
```bash
west update
west zephyr-export
```

## 5.3. Build Each Node

### Camera Node (ESP32-CAM)
Install ESP32 toolchain (ESP-IDF)

Flash camera firmware:
```bash
idf.py build flash
```

### Base Node (Zephyr)
```bash
west build -b xiao_ble/nrf52840/sense -d base/build base
west flash
```

### Servo Node (Zephyr)
```bash
west build -b xiao_ble/nrf52840/sense -d servo/build servo
west flash
```

### Tracked Node (Zephyr)
```bash
west build -b xiao_ble/nrf52840/sense -d Accelerometer/build Accelerometer
west flash
```

---

# 6. Node Configuration

## 6.1. Base Node
The base node runs:
- 5 threads (RX, Filter, TX, GUI, IMU)
- Kalman filter with numerical guards
- BLE reconnection state machine for robustness

## 6.2. Servo Node
- Receives joint angles via NUS
- Uses PWM for servo control (20ms period)
- Enforces joint limits + IK reachability checks

## 6.3. Camera Node
- Performs centroid extraction
- Sends coordinates via UART to Base Node

## 6.4. Tracked Node
- Receives tracking input from IMU
- Sends motion data to base node for filtering

---

# 7. Running the System

## 7.1. Start the Base Node
The base node automatically:
- Enable BLE
- Scans for servo node
- Connects + subscribes to NUS
- Start IMU sampling at 20ms intervals

## 7.2. Start the Camera Node
- Power ESP32-CAM
- Ensure UART connection to base node established
- Confirm camera tracking output appears in logs

## 7.3. Start the Servo Node
- Power servos
- Confirm NUS connection established

## 7.4. Start the Tracked Node
- Connects to BLE
- Stars receiving IMU data

---

# 8. Shell Commands (Runtime Control)

The base node exposes a set of shell commands for debugging, testing, and controlling system behaviour at runtime.

| Command | Description |
|--------|-------------|
| `tracking_start` | Enables live tracking (`filter_running = 1`). |
| `tracking_stop` | Disables tracking. |
| `record` | Starts a 10‑second movement recording. |
| `playback` | Replays the last recorded movement. |
| `draw_rectangle [step_delay]` | Starts the rectangle‑drawing thread with optional step delay. |
| `stop_rectangle` | Stops the rectangle‑drawing thread. |
| `low_power_on` / `low_power_off` | Toggles low‑power mode. |
| `toggle_watchdog_print` | Enables/disables watchdog debug output. |
| `pause_gui` / `resume_gui` | Pauses or resumes GUI telemetry updates. |

---

# 9. Troubleshooting

## BLE Not Connecting
- Ensure the servo node is powered.  
- The base node automatically rescans and reconnects on failure.  
- Check that NUS service is enabled and advertising.  

## IMU Data Stale
- Base node purges the IMU message queue on reconnect.  
- Ensure IMU sampling thread is running (20 ms interval).  

## Servo Not Moving
- Verify PWM device readiness (`pwm_is_ready_dt`).  
- Check joint limit enforcement in the IK solver.  
- Ensure servo power supply (5–6 V) is stable.  

## Filter Unstable
- Invalid `dt` values (`< 5 ms` or `> 1 s`) are automatically rejected.  
- Ensure camera timestamps are being received.  
- Check for stale camera frames (prediction‑only mode may be active).  

---
