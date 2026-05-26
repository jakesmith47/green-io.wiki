# Index

- [Physical Sensors and/or Actuators](#physical-sensors-and-actuators)
- [Networking](#networking)
- [Techniques and Methods](#techniques-and-methods)
- [ZephyrRTOS Features](#zephyrrtos-features)
- [Reliability and Robustness](#reliability-and-robustness)
- [Visualisation](#visualisation)
- [Key Performance Indicators (KPI)](#key-performance-indicators)
- [Poster](#poster)
- [Other](#other)

---

# Physical Sensors and Actuators

## Overview
The system integrates multiple physical sensors and actuators to enable real‑time tracking, motion estimation, and closed‑loop control. These components form the foundation of the project’s sensing‑fusion‑actuation pipeline.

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

## Overview
The project uses a distributed multi‑node architecture built on both Bluetooth and Wi‑Fi communication. Each node has a clearly defined role, and the networking layer ensures low‑latency, fault‑tolerant data exchange between sensing, computation, and actuation components. The system supports both node‑to‑node and node‑to‑PC communication, enabling real‑time visualization and 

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

## Overview
This project integrates multiple advanced techniques from embedded systems, sensing, and distributed IoT architectures. The system combines real‑time tracking, multi‑sensor fusion, synchronized multi‑node communication, and web‑based visualization into a cohesive, fault‑tolerant platform. The following sections summarise the key methods used and how they contribute to system performance and reliability.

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

## Overview
The system is a distributed multi-node BLE sensor fusion platform running on XIAO BLE nRF52840 Sense boards, leveraging Zephyr's real-time kernel, driver subsystems, and Bluetooth stack.

## Kernel Features
| Feature | API | Usage |
|---------|-----|-------|
| Threads | `k_thread_create()`, `K_THREAD_DEFINE()` | 5 threads: RX, Filter, TX GUI, IMU, BLE TX |
| Message Queues | `K_MSGQ_DEFINE()`, `k_msgq_put/get/purge()` | 3 queues for thread-safe inter-thread data passing |
| Semaphores | `K_SEM_DEFINE()`, `k_sem_give/take/reset()` | 3 semaphores: IMU ready, NUS connected, NUS subscribed |
| Mutexes | `K_MUTEX_DEFINE()`, `k_mutex_lock/unlock()` | Protects shared camera data between RX and filter threads |
| Timers | `K_TIMER_DEFINE()` | Servo slew-rate control at 20ms period |
| Precise Timepoints | `sys_timepoint_calc()`, `sys_timepoint_timeout()` | Drift-free 20ms IMU sampling intervals |
| Scheduling | `k_yield()`, priority levels 2–7 | Priority-based preemptive scheduling |
| Atomics| `atomic_t` | Atomic variables for thread safe operations|
| Watchdog Timer | `CONFIG_WATCHDOG=y` | System uses hardware watchdog timers to guarantee recovery from unexpected lockups |


## Memory / Performance
| Feature | Detail |
|---------|--------|
| Static Stack Allocation | `K_THREAD_STACK_DEFINE()` — 1–4KB per thread, ~12KB total |
| Heap Pool | `CONFIG_HEAP_MEM_POOL_SIZE=32768` (32KB) |

## Advanced Libraries
| Subsystem | Config / APIs |
|-----------|---------------|
| **Bluetooth LE** | Central + Peripheral + Observer; GATT client; NUS service |
| **NUS (Nordic UART)** | `CONFIG_BT_ZEPHYR_NUS=y`, `bt_nus_send()`, `bt_nus_cb_register()` |
| **Sensor Framework** | `CONFIG_SENSOR=y`, LSM6DSL driver with global thread trigger |
| **PWM** | `pwm_set_pulse_dt()`, `PWM_DT_SPEC_GET()` — servo motors |
| **UART** | `CONFIG_UART_INTERRUPT_DRIVEN=y`, `uart_poll_out()` — GUI data stream |
| **I2C / SPI** | `CONFIG_I2C=y`, `CONFIG_SPI=y` — sensor bus interfaces |
| **Shell** | `SHELL_CMD_ARG_REGISTER()` — runtime tuning and diagnostics |
| **Logging** | `LOG_MODULE_REGISTER()`, `LOG_INF/ERR/DBG()` |
| **Device Tree** | Custom bindings (`pwm-servo.yaml`), board overlays, `DT_ALIAS()`, `DT_NODELABEL()` |


## Low Power Considerations
| Feature | Detail |
|---------|--------|
| Low Power Mode | Shell command to go into a Low Power Mode with decreased BLE advertising speeds and pauses in update loops|
| Sleep-state pinctrl | `&pwm0_sleep` with `low-power-enable` in device tree overlay |
| Time-gated sampling | `sys_timepoint_calc()` minimises CPU wake-ups at exact 20ms intervals |
| Semaphore-gated TX | BLE TX thread blocks until connection + subscription confirmed |
| Single BLE connection | Accelerometer uses `CONFIG_BT_MAX_CONN=1` to minimise radio overhead |


---

# Reliability and Robustness

## Overview
The system implements multiple layers of fault tolerance to ensure continuous operation in a distributed BLE sensor fusion environment. Key strategies include automatic reconnection, graceful degradation on transient faults, strict input validation, and thread-safe shared data access.

## Automatic BLE Reconnection
The base station implements a full recovery state machine on disconnection:

- **Disconnect → clear state → rescan** happens automatically with no user intervention  
- **Connection failure** resets context and restarts scanning  
- **Accelerometer node** blocks its TX thread via semaphore reset, then re-enters wait loop  
- **Stale IMU data** is purged using `k_msgq_purge()` so reconnection starts fresh  

## Error Checking at System Boundaries

Every hardware subsystem is validated before use:

| Boundary | Check | Outcome on Failure |
|---------|-------|--------------------|
| IMU sensor | `device_is_ready()` | Returns `-ENODEV`, halts init |
| Sensor config | `sensor_attr_set()` return code | Propagates error to `main()` |
| BLE stack | `bt_enable()` return code | Logs + returns error |
| GATT discovery | `bt_gatt_discover()` return code | Logs failure at each stage |
| UART | `device_is_ready(uart_dev)` | Skips transmission |
| PWM servo | `pwm_is_ready_dt()` | Returns early, no actuation |
| PWM set | `pwm_set_pulse_dt()` return code | Logs error |

## Graceful Degradation

The system never crashes on transient faults — it skips and continues:

| Scenario | Behaviour |
|----------|-----------|
| IMU fetch fails | Continue — retries next 20 ms cycle |
| Unknown BLE message type | Logged and skipped |
| Kalman filter: invalid `dt` | Rejected if `< 5 ms` or `> 1 s` |
| No camera update available | Filter runs prediction-only with 50 ms sleep |
| Servo receives invalid target | IK solver returns false; servo holds last valid position |
| Singular covariance matrix | Skips Kalman update (prevents NaN propagation) |
| Watchdog-Based System recovery | A hardware watchdog timer provides a final layer of protection against unrecoverable faults |

## Thread Safety

| Mechanism | Protects | Location |
|-----------|----------|----------|
| `K_MUTEX_DEFINE(filter_cam_mutex)` | Camera data shared between RX and filter threads | `filter.c` |
| `K_SEM_DEFINE(nus_connected_sem)` | Gates TX until BLE connected | `ble.c` |
| `K_SEM_DEFINE(nus_subscribed_sem)` | Gates TX until CCCD enabled | `ble.c` |
| Per-connection `conn_ctx_t[]` | Isolates state for concurrent BLE connections | `ble_central.c` |

## Input Validation & Bounds Checking

- Null pointer guards in all parsers: `if (!msg || !out) return false`
- Message type ID validation before parsing payload
- Buffer overflow prevention:  
  `if (len >= NUS_RX_MAX_LEN) return -EMSGSIZE`
- IK reachability check: rejects targets outside arm workspace
- Joint limit enforcement: prevents servo commands exceeding safe mechanical range
- Cosine clamping:  
  `if (c2 > 1.0f) c2 = 1.0f` — prevents `acos()` domain error

## Queue Overflow Handling

- `K_NO_WAIT` puts detect full queues without blocking the producer (acceptable data loss for real-time IMU)
- `k_msgq_purge(&imu_msgq)` on disconnect clears stale backlog
- NUS RX queue sized at depth **20** to absorb BLE packet bursts
- `gui_tx_send()` returns error code so callers can react to queue-full conditions

## Numerical Robustness (Kalman Filter)

- Initialisation guard: `if (!kf || !kf->initialised) return`
- Timestep rejection prevents overflow and numerical instability
- Singular matrix detection prevents divide-by-zero in covariance update

---

# Visualisation

## Overview
The project includes a fully interactive visualization and control dashboard that provides real‑time insight into system behaviour. The dashboard acts as the primary human–machine interface, enabling monitoring, debugging, and direct actuation of the robotic arm. It telemetry streams and command inputs into a unified, responsive interface.

## Non-Trivial Visualisation
- Real-time telemetry:
  * Target coordinates
  * IK Angles
  * Accelerometer readings
  * Node status
- Graphical interface

## PC -> Node Shell Commands
| Command | Usage | Description |
|--------|--------|-------------|
| **tracking_start** | `tracking_start` | Starts live tracking by setting `filter_running = 1`. Prints “Live tracking started”.  |
| **tracking_stop** | `tracking_stop` | Stops live tracking by setting `filter_running = 0`. Prints “Live tracking stopped”.  |
| **record** | `record` | Begins a 10‑second movement recording. Resets counters, sets `recording = 1`, prints “Recording started (10s)”.  |
| **playback** | `playback` | Stops live tracking and spawns a playback thread to replay the last recording. Prints “Playback started”.  |
| **draw_rectangle** | `draw_rectangle [step_mm delay_ms]` | Starts a rectangle‑drawing thread. Optional parameters override default step size and delay. Prints chosen parameters.  |
| **stop_rectangle** | `stop_rectangle` | Stops the rectangle‑drawing thread by clearing `rect_running`. Prints “Stopping rectangle drawing…”.  |
| **low_power_on** | `low_power_on` | Enables low‑power mode: slows BLE advertising and IMU sampling. Prints “Low power mode enabled”.  |
| **low_power_off** | `low_power_off` | Disables low‑power mode: restores normal BLE advertising and IMU sampling. Prints “Low power mode disabled”.  |
| **toggle_watchdog_print** | `toggle_watchdog_print` | Toggles periodic watchdog debug printing. Prints new state (`0` or `1`).  |
| **pause_gui** | `pause_gui` | Disables GUI updates by setting `gui_enabled = 0`. Prints “Pausing GUI thread…”.  |
| **resume_gui** | `resume_gui` | Re‑enables GUI updates by setting `gui_enabled = 1`. Prints “Resuming GUI thread…”.  |
| **set_led** | `set_led <on/off>` | Sends BLE command to toggle the camera LED. Validates input and prints resulting LED state.  |

---

# Key Performance Indicators

## Documentation
- Full GitHub Wiki with:
  * Progress logs
  * Subsystem breakdowns
  * Architecture diagrams
  * Installation instructions
  * Usage instructions

## Git Commit History
- Frequent commits showing incremental development
- Clear commit messages
- Evidence of week-by-week progress

## Project KPIs Achieved
The following KPIs define the measurable success criteria for the green‑io project.  
Each KPI corresponds directly to a core system requirement and is evaluated during the final demonstration.

---

## Key Performance Indicators (Achieved)

The following KPIs represent the measurable outcomes successfully demonstrated by the green‑io system.  
Each KPI reflects real, verified system behaviour during final integration and testing.

---

### **KPI 1 — Stable Wireless Device Communication (Achieved)**

All BLE/NUS links operated reliably during continuous system use.

- Accelerometer node maintained a stable BLE connection to the base node.
- Servo controller remained connected and responsive throughout operation.
- Automatic reconnection logic successfully recovered from transient disconnects without user intervention.
- No communication failures prevented downstream processing.

**Outcome:** Wireless communication remained stable for the full duration of testing and demo‑ready operation.

---

### **KPI 2 — Functional Algorithm Pipeline (Achieved)**

All four algorithms in the processing pipeline performed within acceptable bounds:

- **Colour segmentation** consistently detected the tracking wand under normal lighting.
- **Centroid estimation** produced stable 2D coordinates suitable for filtering.
- **Kalman filter** generated smooth, numerically stable position estimates.
- **Inverse kinematics** produced valid servo angles for all reachable positions.

**Outcome:** The full perception → filtering → IK pipeline operated continuously and produced usable control outputs.

---

### **KPI 3 — Servo Arm Mirrors Target Movement (Achieved)**

The robotic arm successfully replicated the 2D position of the tracked wand.

- The arm reached the expected approximate position for **five or more distinct target points**.
- Movements were smooth and followed the filtered trajectory.
- No invalid or out‑of‑range servo commands occurred during operation.

**Outcome:** The arm reliably mirrored user‑driven target motion within the camera’s field of view.

---

### **KPI 4 — Real‑Time Web Dashboard Operation (Achieved)**

The web dashboard connected to the base node and updated all panels in real time.

- Raw vs filtered chart updated continuously.
- 2D position tracker reflected live Kalman output.
- System status panel accurately displayed node connectivity and telemetry.
- No freezing, stale data, or dropped updates occurred during testing.

**Outcome:** Dashboard provided accurate, real‑time visualisation of the entire system state.

---

### **KPI 5 — Full End‑to‑End System Integration (Achieved)**

All components operated together as a unified, continuous pipeline:

- Camera tracking  
- BLE sensor streaming  
- Kalman filtering  
- Inverse kinematics  
- Servo actuation  
- Web dashboard visualisation  

The system ran without requiring restarts or manual recovery.

**Outcome:** The complete sensing‑fusion‑actuation pipeline functioned as an integrated, stable system.

---

# Poster

![Poster](https://github.com/jakesmith47/green-io/wiki/images/poster.png)

---

# Other

## Innovation and Creativity
- Full closed-loop vision-guided servo system
- Real-time IK + Kalman fusion on embedded systems

## Physical Demonstration
- Physical 2-joint robotic arm
- Camera-tracked target demonstration

## USB Interfacing
- USB serial debugging
- USB monitoring
