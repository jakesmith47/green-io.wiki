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

## Overview
The system is a distributed multi-node BLE sensor fusion platform running on XIAO BLE nRF52840 Sense boards, leveraging Zephyr's real-time kernel, driver subsystems, and Bluetooth stack.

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
