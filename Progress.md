# Project Progress Log

## Overview
This log documents the week by week development of the embedded system project, covering camera processing, servo actuation, inverse kinematics, accelerometer integration, Kalman filtering, multi node communication, and web interfacing.

---
## Week 1 (Ideation and System Architecture) 05/05 – 12/05
### Summary
Week 1 focused on defining the system concept, identifying subsystem responsibilities, and establishing the architecture for a multi node embedded system involving sensing, actuation, and camera based tracking.
### Completed
- Defined overall project scope and functional requirements
- Identified core subsystems:
  - Camera module
  - Servo actuation module
  - Accelerometer module
  - Base node (Kalman filtering + fusion)
  - Web interface
- Designed high level data flow between nodes
- Drafted initial coordinate frame relationships
- Selected communication protocol for inter node messaging
### In Progress
•  Early conceptualisation of IK requirements
•  Preliminary ideation of system requirements
•  Communication protocol design
### Blockers / Issues
• None significant; week focused on planning

---
## Week 2 (Subsystem Development and core algorithms) 12/05 – 19/05
Week 2 focused on implementing the first functional subsystems: servo actuation, 2 joint inverse kinematics, coordinate conversion, and early camera tracking. Communication between the servo node and base node was established.
### Subsystem Breakdown
#### Servo Actuation
- Implemented PWM based servo control
- Verified stable actuation for 2 joint mechanism
- Added angle clamping and safety limits
- Mapped servo angles to physical joint ranges

![Robot arm range of motion](https://github.com/jakesmith47/green-io/wiki/images/robot-rom.png)

In the above graph, the red outline shows the reach of the robot arm. The green rectangle shows the area that the camera space will be mapped to.

#### Inverse Kinematics (2 Joint System)
- Wrote IK solver for planar 2 link arm
- Converted target (x, z) coordinates into joint angles (θ₁, θ₂)
- Validated solver outputs against physical geometry

#### Coordinate Conversion
- Defined coordinate frame for camera → base → servo
- Implemented transformation pipeline for target points
- Ensured consistency between physical and mathematical models

#### Base to Servo Node Communication (NUS)
- Established NUS link between servo node and base node
- Implemented message format for transmitting joint angles
- Added basic acknowledgement and error handling

#### Camera Tracking
- Implemented initial object/feature tracking
- Extracted target centroid for IK input
- Synced camera frame timestamps with base node processing loop

![Camera Tracking Development Video](https://github.com/jakesmith47/green-io/wiki/images/IMG_1863.gif)


### In Progress
- Improving tracking stability
- Refining IK solver for edge case positions

### Blockers / Issues
- Initial camera module (ov2640) was non-functional, a replacement module was purchased instead
- Some jittering and unresponsiveness in servo actuation

---

## Week 3 (Integration & System Coordination) 19/05 – 26/05
Week 3 focused on integrating all subsystems into a unified pipeline. Communication between nodes was stabilised, camera frames were aligned with IK computations, and the system began functioning as a cohesive whole.

### Subsystem Breakdown
#### Multi Node Communication
- Integrated camera node, base node, and servo node
- Established consistent message formats across all nodes
- Ensured reliable delivery of sensor and control data

#### Frame Coordination (Camera ↔ IK Solver)
- Synced camera frame timestamps with IK solver update cycle
- Ensured each IK computation used the correct frame data
- Reduced jitter caused by asynchronous updates
- Added smoothing to target positions before IK processing with Kalman Filtering

#### System Integration
- Combined camera tracking → coordinate conversion → Kalman Filtering → IK → servo actuation
- Verified end to end loop stability
- Tuned timing parameters for responsiveness
- Validated behaviour under rapid target movement

![Kalman Filter initial testing and tunning](https://github.com/jakesmith47/green-io/wiki/images/IMG_1884.gif)

Kalman Filter initial testing and tunning

#### Accelerometer + Base Node
- Integrated accelerometer data into base node
- Prepared data pipeline for Kalman filtering
- Ensured accelerometer timestamps aligned with other subsystems

#### Kalman Filtering (Base Node)
- Integrated preliminary Kalman filter into the data flow
- Tested fusion of accelerometer + camera data
- Improved stability of target estimation

#### Web based interfacing
- Implemented WebSocket channel for low‑latency telemetry
- Synced UI updates with camera frame timestamps and IK solver outputs
- Unified dashboard combining:
  - Target coordinates
  - Accelerometer reading
  - IK Angles

### Blockers / Issues
- None

---

# Subsystem Update Index

- [Camera Development](#camera-development)
- [Servo Actuation](#servo-actuation)
- [Inverse-Kinematics--Coordinate-Mapping](#inverse-kinematics--coordinate-mapping)
- [Accelerometer-Integration](#accelerometer-integration)
- [Kalman-Filtering](#kalman-filtering)
- [Multi-Node-Communication](#multi-node-communication)
- [System-Integration](#system-integration)
- [Web Interface](#web-interface)

---

# Subsystem Logs (Chronological)

## Camera Development

### Week 1
- Defined camera’s role in system architecture
- Planned coordinate frame alignment with base node

### Week 2
- Implemented initial object/feature tracking
- Extracted centroid for IK solver input
- Synced camera timestamps with base node

### Week 3
- Synced camera frames with IK solver update cycle
- Reduced jitter via smoothing
- Validated end to end camera → IK → servo loop

---

## Servo Actuation

### Week 1
- Identified servo requirements and mechanical constraints

### Week 2
- Implemented PWM control for 2 joint mechanism
- Added angle clamping and safety limits
- Verified stable actuation and range mapping

### Week 3
- Integrated servo control with IK outputs
- Tuned timing for smoother motion
- Validated responsiveness under rapid target changes

---

## Inverse Kinematics & Coordinate Mapping

### Week 1
- Drafted IK requirements and geometry assumptions

### Week 2
- Implemented 2 link IK solver
- Converted (x, z) → (θ₁, θ₂)
- Added elbow up/down branch logic
- Validated solver against simulated geometry

### Week 3
- Synced IK solver with camera frame timing
- Added smoothing to target positions
- Verified stable IK output during full system integration

---

## Accelerometer Integration

### Week 1
- Identified accelerometer role in system fusion

### Week 2
- Basic integration planned (no major implementation)

### Week 3
- Integrated accelerometer data into base node
- Synced timestamps with other subsystems
- Prepared data for Kalman filtering

---

## Kalman Filtering

### Week 1
- Defined state vector and fusion goals

### Week 2
- Drafted initial prediction/update equations

### Week 3
- Implemented preliminary Kalman filter
- Fused accelerometer + camera data
- Improved stability of target estimation

---

## Multi-Node Communication

### Week 1
- Selected communication protocol and message structure

### Week 2
- Implemented NUS communication between servo and base node
- Added acknowledgements and error handling

### Week 3
- Integrated all nodes (camera, base, servo)
- Standardised message formats across system

---

## Web Interface

### Week 1
- Defined requirements for remote monitoring and control
- Selected communication method (REST/WebSocket) for real‑time updates
- Drafted initial layout and structure

### Week 2
- Set up basic Web socket for data visualisation
- Verified connectivity between web client and base node

### Week 3
- Full integration and testing of Web socket and GUI

---

## System Integration

### Week 1
- High level architecture drafted

### Week 2
- Subsystems developed independently

### Week 3
- Full pipeline integrated:
  - Camera tracking
  - Coordinate conversion
  - IK solver
  - Servo actuation
  - Web based interfacing
- Validated end to end behaviour
- Tuned timing and reduced latency errors

