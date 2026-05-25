# Index

- [Physical Sensors and/or Actuators](#physical-sensors-and-actuators)
- [Networking](#networking)
- [Techniques and Methods](#techniques-and-methods)
- [ZephyrRTOS Features](#zephyrrtos-features)
- [Reliability and Robustness](#reliability-and-robustness)
- [Visualisation](#visualisation)
- [Key Performance Indicators (KPI)](#key-performance-indicators)
- [Poster] (#poster)
- [Other] (#other)

---

# Physical Sensors and Actuators

## Physical Sensors used
- 6 DOF IMU accelerometer and gryo
  * Provides orientation and motion data
  * Used for sensor fusion and stability estimation

- ESP32-CAM Camera module
  * Used for real-time object tracking and target detection
  * Provides centroid coordinates for IK solver
  * Non-trivial sensor (vision-based)


## Actuators used
- Two-joint servo arm (MG996R)
  * Controlled via PWM
  * Receives IK-computed joint angles
  * Integrated into closed-loop control pipeline

---

# Networking

## Network nodes
- Camera node (ESP32-CAM) - for tracking motion and converting into fixed-frame coordinate data
- Base node (Zephyr device) - data fusion with Kalman filtering to smooth camera data and deliver to servo node
- Servo node (Zephyr device) - converting data to actuation via servo motors
- Web Dashboard

## Networking Technologies
- Bluetooth (NUS)
  * Used for communication between servo node and base node
  * Custom message protocol for joint angles

- Serial UART
  * Used for communication between ESP32-CAM and base node

- Wi-Fi
  * Used for web interface communication

---

# Techniques and Methods

## Localisation and Tracking
- Camera performs object tracking
- Centroid extraction -> IK solver -> servo actuation
- Accelerometer contributes to motion estimation

## Time Synchronisation
- Camera frame timestamps aligned with IK Solver
- Accelerometer timestamps aligned with base node processing
- Reduces jitter and improved stability

## Data Fusion
- Kalman filtering
  * Camera position estimates
  * Accelerometer motion/orientation data

- Produces smoother and more reliable target estimation

## IoT Techniques
- NUS (Bluetooth) for low latency node-to-node control

---

# ZephyrRTOS Features

## Kernel Features
- Threads `k_thread` - RX, Filter, TX GUI, IMU, BLE TX
- Message Queues `k_msgq`- For inter-thread data passing (NUS RX, GUI TX, IMU filter input)
- Semaphores `k_sem` - IMU ready, NUS connected and NUS subscribed
- Mutexes `k_mutex` - Protects camera data access
- Sleep/Timing `k_sleep`, `k_uptime` - Thread delays and timestamps
- Precise Timepoints `sys_timepoint_calc` - Exact IMU sampling intervals
- Scheduling `k_yield` - Cooperative scheduling with priority-based preemption

## Memory / Performance
- Stack Allocation `K_THREAD_STACK_DEFINE`
- Heap Pool `CONFIG_HEAP_MEM_POOL_SIZE`
- Zero-copy messaging `memcpy`
- Newlib C

## Advanced Libraries
- Bluetooth LE - Full stack: Central + peripheral + observer, GATT client, NUS service
- BLE Advertising
- BLE GATT Discovery
- Nordic UART Service
- Sensor Framework `CONFIG_SENSOR`
- Sensor APIs
- PWM
- UART
- I2C
- SPI
- Logging

## Low Power Considerations
- Sleep-state pinctrl `low-power-enable`
- Time-gated sampling - ensures minimal CPU usage
- Semaphore-gated TX - BLE TX thread blocks until connection + subscription, avoids idle processing
- Yielding on no-op - Filter thread yields when no camera update needed
- Single BLE connection mode - Accelerometer node minimises radio overhead by preventing excessive connections

---

# Reliability and Robustness
