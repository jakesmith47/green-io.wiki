# Green-Io: Data-Fusion Robotic Motion Controller
**Long Title:** ESP32-Cam Vision-Guided XY Robotic Arm with Kalman-Filtered Motion Tracking 

**Group Members:** Jed Green, Jake Smith, Nick Danka 

## Contents
- [Project and Scenario Description](#project-and-scenario-description)
- [Hardware Architecture](#hardware-architecture)
- [Top-Level Software Flowchart](#top-level-software-flowchart)
- [Sensor Integration](#sensor-integration)
- [Wireless Network Communication](#wireless-network-communication)
- [Dashboard Design](#dashboard-design)
- [Algorithms](#algorithms)
- [DIKW Pyramid Abstraction](#dikw-pyramid-abstraction)
- [Project Management](#project-management)
- [RTOS Advanced Libraries](#rtos-advanced-libraries)
- [Team Member Roles](#team-member-roles)
- [Deliverables and KPIs](#deliverables-and-kpis)

## Project and Scenario Description
This project demonstrates an embedded system for remotely controlling a robotic arm in environments where direct human interaction is unsafe, such as laboratories handling corrosive chemicals, toxic compounds, or biohazardous materials.

An operator stands safely outside the containment area and controls the robotic arm using a tracking wand with a brightly coloured surface which is observed by an ESP32 CAM positioned outside the hazardous zone. Rather than sending a video stream or image frames to a computer to perform the image processing, the ESP32 CAM performs lightweight onboard image processing to extract only the 2D position of the operator’s wand.
* This eliminates the need for a dedicated computer
* Reduces system cost and complexity
* Minimises data bandwidth
* Keeps all electronics outside the hazardous enclosure

Because the ESP32 CAM has limited processing power, its vision updates are periodic, not continuous.

To improve the motion estimates between camera updates, the tracking wand contains a Seeed XIAO nRF52840 with an onboard accelerometer. This device acts as the tracked node and transmits acceleration data to the base node over Bluetooth. While the camera provides absolute position measurements, the accelerometer provides information about how the wand is moving between those measurements.

The base node combines the camera position data and acceleration data using a Kalman filter. The Kalman filter uses the camera measurements to correct the estimated position, while the acceleration data helps predict how the target moves between camera updates. This produces a smoother and more reliable estimate of the wand’s position than either sensor could provide alone.

The fused position estimate drives a robotic arm that can perform delicate laboratory tasks such as:
* Picking up and placing chemical vials
* Transferring samples between containers
* Opening, rotating, or sealing vessels
* Operating pipettes, valves, or dispensers
* Handling and disposing of hazardous waste

The operator may therefore remain physically separated from dangerous materials while still achieving intuitive, fine-grained control.

The benefit of this architecture is that it avoids the need for an expensive and complex PC-based vision system. Instead, the system uses lightweight, low-cost embedded devices to collect complementary sensor data and combine it into a stable position estimate for controlling the robotic arm.

## Hardware Architecture
![Hardware Diagram](https://github.com/jakesmith47/green-io/wiki/images/hardware-diagram.png?raw=true)

### ESP32-CAM

1x ESP32-CAM is required to run the camera node

### Seeed XIAO nRF52840

3x Seeed XIAO nRF52840 are required to run the Tracked Node, Base Node and Servo Control Node.

### Servos
The 2 servos for the robot arm will be FT5320M. These were chosen for their higher torque compared to 9g micro servos.

https://core-electronics.com.au/feetech-ft5320m-aluminium-servo-20kg-cm.html

### Power supply

Power can be provided to the servos either with a variable bench power supply or a DC-DC Buck converter:

https://www.altronics.com.au/p/z6334-dc-dc-buck-module-3-40v-input/?gad_source=1&gad_campaignid=22345927355&gbraid=0AAAAADqpZbKx_sBt-_RGTQ0bLfeh1Eu_O&gclid=Cj0KCQjw_IXQBhCkARIsADqELbJ5IGEkrEDzH-l410b_gb4MRU71zZyR3O6kVnQY3iaKU_1tKGeLkQUaAml7EALw_wcB

The stall current of the servos are 3A, and 6V input voltage. This is where the 36W power requirement comes from. 2x of the buck converters linked above would be sufficient. A 24V power supply capable of supply capable of providing 1.5A is required to provide power to the buck converters, these are very common.


## Top-Level Software Flowchart
![Software Flowchart](https://github.com/jakesmith47/green-io/wiki/images/software-flow-chart.png?raw=true)

## Sensor Integration
### ESP32-CAM Image Sensor
The first sensor used is the ESP32-CAM image sensor, which is used to detect the tracking using lightweight colour based image processing. The camera node processes each frame locally and outputs an estimated 2D position of the wand as well as a timestamp. 

The camera will be placed above looking down at the tracking wand, using the table as a background. This will increase the reliability of the image processing algorithm.

**Required sensor Data:**
* 2D wand position in pixel coordinates: (x_pixel, y_pixel)
* Timestamp of image capture
* Detection confidence/number of pixels

**Purpose:**
* Periodically provide tracking wand's 2D position to update the Kalman filter

### Seeed Studio XIAO nRF52840 Sense **IMU**
The second sensor used is an inertial measurement unit (IMU) fitted to the Seeed Studio XIAO nRF52840 Sense. The acceleration information from this sensor is used to provide short-term motion information for the Kalman filter.

The tracking wand will be held in a known consistent orientation relative to the camera and will not be rotated. That way the tracked node knows how to convert the acceleration data from the wand's reference frame into the camera's reference frame.

As the camera is placed above the tracking wand, acceleration in the up/down direction can be ignored. This is favourable as this axis has gravity acting on it. Using this geometry allows gravity to be ignored instead of having to be compensated for.


**Required sensor Data:**
* 2D wand's acceleration in the plane normal parallel to the camera's sensor: (a_x, a_y).
* Timestamp of acceleration
* Optional: Gyroscope data to detect if wand has been rotated

**Purpose**
* The constant stream of acceleration data is used in the Kalman estimate phase between camera frames to provide a smoother estimation of the wands position.

## Wireless Network Communication
The system uses a star network topology based on Bluetooth Low Energy. The base node acts as the central coordinator, while the camera, tracked and servo controller nodes operate as peripheral devices. Each peripheral exposes a Nordic UART Service connection, allowing structed sensor data and servo commands to be transmitted using BLE GATT notifications or writes. 

A USB UART connection from the base node to a PC is used for a web dashboard visualisation as well as for debugging. 


### Message Formats and Estimated Required Data Rates:
The messages will be formatted as Comma Separated Variables, allowing easy parsing at the receiving end. Each Message will begin with an identifier to show what information the packet contains, then a timestamp, followed by the information.

**Tracked Node-> Base Node:**
`IMU,<timestamp_ms>,<ax>,<ay>`

ax/ay is the in-plane acceleration from the IMU in mm/(s^2).

Data rate estimation:
"IMU" -> 3 bytes; 
timestamp_ms -> 4 bytes;
ax -> 2 bytes;
ay -> 2 bytes;

Total 11 bytes per transmission. The accelerometer should provide a fast stream of information as its purpose is to provide data between camera frames. Say an update rate of 50Hz:

**Data Rate = 50 * 11 * 8 = 4.4 kbit/s**

**Camera Node -> Base Node**
`CAM,<timestamp_ms>,<x_px>,<y_px>,<confidence>`


x_px/y_px is the detected position (measured in pixels) of the tracked node in the camera's reference frame.

confidence is a score of how strong measurement was. Can be calculated by (no. pixels averaged to find position)/(A calibrated value that represents the number of pixels seen in a 'good' measurement)


Data rate estimation:
"CAM" -> 3 bytes; 
timestamp_ms -> 4 bytes;
x_px-> 2 bytes;
y_px-> 2 bytes;
confidence -> 2 bytes;

Total 13 bytes per transmission. The camera node is limited by the time it takes to process each frame. For a conservative estimate say the update rate is 10Hz:

**Data Rate = 10 * 13 * 8 = 1.04 kbit/s**

**Base Node-> Servo Control Node**
`SRV,<timestamp_ms>,<x_filt>,<y_filt>`

x_filt/y_filt is the estimated position (output of kalman filter) of the tracked node, in mm, in the camera's reference frame. 

Data rate estimation:
"SRV" -> 3 bytes; 
timestamp_ms -> 4 bytes;
x_filt-> 2 bytes;
y_filt-> 2 bytes;

Total 11 bytes per transmission. The servos should move every time there is a new position, which is limited by how fast the base node performs the Kalman filter prediction. This is limited by the how fast it receives updated accelerometer information. Assuming this is the slowest link, the servo control update rate should be at least equal to the IMU information update rate. 

For 50 Hz:

**Data Rate = 50 * 11 * 8 = 4.4 kbit/s**

**Base -> PC**
`CMP,<timestamp_ms>,<x_raw>,<y_raw>,<x_filt>,<y_filt>,<ax>,<ay>,<confidence>`

x_raw/y_raw is the position of the tracked node, as estimated by the camera prior to the kalman filter, converted from pixels to mm.


Data rate estimation:
"CMP" -> 3 bytes; 
timestamp_ms -> 4 bytes;
x_raw-> 2 bytes;
y_raw-> 2 bytes;
x_filt-> 2 bytes;
y_filt-> 2 bytes;
ax-> 2 bytes;
ay-> 2 bytes;
confidence -> 2 bytes;

Total 19 bytes per transmission. The PC should update as quickly as the Kalman Filter and the Servos so that the most recent information is displayed to the user.

For 50hz:

**Data Rate = 50 * 19 * 8 = 7.6 kbit/s**

All the data rates are within the limits of the communications protocols used.

### Message Protocol Diagram:
![Message Protocol Diagram](https://github.com/jakesmith47/green-io/wiki/images/network-topology.png?raw=true)

Note: If unable to run Zephyr on the ESP32-CAM, its connection may be changed to a UART connection. Further testing will evaluate if BLE NUS is suitible.

## Dashboard Design 

The web dashboard provides a real time monitoring system and visualisation interface for the tracking system, accessible from any browser on localhost. It will display the live arm position, a raw vs filtered position comparison, a motion heatmap, and a system health status for all devices. The dashboard will be implemented as a lightweight custom web application rather than a third party platform. 

The ESP32-CAM performs local image processing and transmits detected positions over Bluetooth LE using NUS to the base node. After the base node applies the filtering, a CSV message will be formatted and sent over to the GUI via USB UART. A Node.js server reads the serial port, parses incoming messages and pushes updates to the browser through WebSocket. 

```
Base Node -> USB UART (CSV) -> Node.js -> WebSocket (JSON) -> Browser
```
**Example Dashboard**
<img width="696" height="614" alt="Screenshot 2026-05-11 at 10 27 41 am" src="https://github.com/user-attachments/assets/24a92f3c-0f18-44a2-8570-d0159e92a602" />
_Generated by Claude_


## Algorithms
### 1. Colour-based image segmentation
The Camera Node uses colour-based image segmentation to detect the handheld tracking wand. The wand has a brightly colour surface so that it can easily be distinguished from the background using simple thresholding. Instead of performing computationally complex feature detection or machine learning, the ESP32-CAM processes each frame by identifying pixel that match the expected colour. Because this algorithm is lightweight, it can be processed locally rather than each frame being transmitted to the PC.

### 2. Centroid estimation
Once the pixels of the tracking wand have been located, the camera node estimates the 2D position of the marker. It does this by averaging the coordinates of the pixels:

$$
x_c = \frac{1}{N}\sum_{i=1}^{N} x_i
$$

$$
y_c = \frac{1}{N}\sum_{i=1}^{N} y_i
$$

where N is the number of detected pixels. The resulting (x_c, y_c) coordinate represents the estimated position of the tracked node in the camera image. A detection confidence can also be calculated based on the number of pixels detected or the density of the blob. 

### 3. Kalman filtering / sensor fusion

The base node combines the camera position measurement with the acceleration data from the tracked node using a Kalman Filter. The camera provides slower absolute position information while the IMU provides higher-rate motion information between camera updates.

A state vector can be defined as:

$$
\mathbf{x} =
\begin{bmatrix}
x \\
y \\
v_x \\
v_y
\end{bmatrix}
$$

The acceleration information will be used during the prediction step to estimate how the tracking wand moves between camera frames:

$$
x_{k+1} = x_k + v_{x,k}\Delta t + \frac{1}{2}a_x \Delta t^2
$$

$$
y_{k+1} = y_k + v_{y,k}\Delta t + \frac{1}{2}a_y \Delta t^2
$$

$$
v_{x,k+1} = v_{x,k} + a_x \Delta t
$$

$$
v_{y,k+1} = v_{y,k} + a_y \Delta t
$$

When a new camera measurement is received, the Kalman filter corrects the predicted state using the measured camera position. This reduces drift from the accelerometer and smooths out noise from the camera measurements. The filtered position is then used as a target position for the robot arm. 

A key benefit of this approach is that the system can continue estimating smooth motion between slower camera updates, improving responsiveness while still using the camera for an absolute reference.


### 4. Coordinate Mapping

The camera node measures the tracking wand's position in pixel coordinates, but the robotic arm operates in a physical workspace. Therefore, the filtered camera position must be mapped into robot coordinates.

Using a simple linear mapping:

$$
x_r = s_x(x_c - x_0)
$$

$$
y_r = s_y(y_c - y_0)
$$

where (x_c, y_c) is the filtered camera coordinates, (x_0, y_0) is the centre of the camera workspace, and s_x, s_y are calibrated scale factors that convert pixels into millimeters. 

### 5. Inverse kinematics for the 2-link arm

The robotic arm is modeled as a 2-link planar arm with lengths L_1 and L_2. The goal of the inverse kinematics is to convert the desired end-effector position (x,y) into required elbow and shoulder joint angles. 

The distance from the base to the target is:

$$
r = \sqrt{x^2 + y^2}
$$

The elbow angle can be calculated using the cosine rule:

$$
\cos(\theta_2) = \frac{x^2 + y^2 - L_1^2 - L_2^2}{2L_1L_2}
$$

$$
\theta_2 = \cos^{-1}\left(\frac{x^2 + y^2 - L_1^2 - L_2^2}{2L_1L_2}\right)
$$

The shoulder angle is then calculated as:

$$
\theta_1 = \mathrm{atan2}(y, x) - \mathrm{atan2}\left(L_2\sin(\theta_2), L_1 + L_2\cos(\theta_2)\right)
$$

These angles are then converted into servo commands. If the target position is outside the reachable workspace, the cartesian coordinate is clamped to a reachable area before the inverse kinematics is applied.


## DIKW Pyramid Abstraction
![Software Flowchart](https://github.com/jakesmith47/green-io/wiki/images/dikw-pyramid2.png?raw=true)

The DIKW pyramid helps explain how raw sensor readings are transformed into robotic actions. At the data level, the system collects raw measurements such as IMU acceleration values, timestamps and raw camera images. These are converted into information by extracting usable elements for the control system. The knowledge layer details how the information is fused through Kalman filtering and colour recognition logic to give the system a coherent understanding of the operators motion. Finally the wisdom layer represents the purpose of the system to allow remote manipulation inside a hazardous laboratory environment, protecting the operator.

## Project Management
<img width="840" height="438" alt="image" src="https://github.com/user-attachments/assets/0f53a7ec-1134-4815-aa24-9da17fa22ba2" />

| Team Member | Role |
|---|---|
| Jake | <ul><li>Web Dashboard</li><li>Accelerometer Device</li><li>Integration and Testing</li><li>Base Device -> GUI</li></ul>|
| Jed | <ul><li>Base Device -> Servo</li><li>ESP32 Camera Module Driver</li><li>Kalman Filtering</li><li>Integration and Testing</li></ul>|
| Nick | <ul><li>Servo Control</li><li>Integrate Filtered Output</li><li>Integration and Testing</li>|
## RTOS Advanced Libraries
1.	ESP-WHO Vision Framework
-	Espressif's vision framework
-	Used for image capture and processing with the ESP32-CAM
2.	zscilib
-	Zephyr Scientific Library
-	Used for mathematical computation and statistical analysis, including inverse
	kinematics solving
3.	TensorFlow Lite Micro (TFLM)
-	Gesture classification
-	Used to implement gesture classification on the ESP32-CAM
4.	Bluetooth Subsystem
-	BLE stack with GATT
-	Used for low-latency IMU streaming
5.	UART Protocol
-	UART transmission protocol with structured messaging
-	Used to structure messages and send data between nodes and computer
6.	CMSIS-DSP
-	Mathematics engine with digital signal processing
-	Highly optimised math engine for matrix manipulation, used for inverse and forward
	kinematics of the robotic arm, as well as trajectory interpolation and PID control
	loops

**Other core ZephyrRTOS libraries and kernel features**

1.	Thread Priorities and Preemption
-	Deterministic scheduling with priority inheritance
-	Ensures Kalman filter and other crucial tasks are prioritised
2.	`k_poll` – Event Multiplexing
-	Wait on multiple events in one thread
-	Single control loop waits for camera packets, IMU packets, safety timers and servo feedback.
3.	`k_msgq` – Message queues
-	Queues for passing small data structure between threads.
-	Passing timestamps, x and y coordinates, IMU data and servo feedback between threads
4.	`k_work` – Work queues
-	Deferred or scheduled tasks outside interrupt context
-	Used to smooth servo motion, create safety timeout actions and post-process sensor data
5.	PWM Subsystem
-	Hardware-abstracted PWM generation
-	Used for stable servo pulse generation to ensure jitter free control even during heavy computation
6.	Watchdog Timer (WDT)
-	Hardware watchdog that resets system if errors occur
-	Used to detect hangs in Kalman filter or control loop, force servos to safe neutral pose on reset
7.	Logging Subsystem
-	Structure asynchronous logging
-	Used to debug camera recognition, track IMU timing and record safety events
8.	SMF – State machine framework
-	Hierarchical state machine
-	Used to keep control logic clean and predictable
9.	`k_mutex` – Mutexes
-	Priority-inheritance mutex for shared data
-	Used to protect shared structures such as Kalman filter state, servo target positions and state machine variables
10.	`k_timer` – High Precision Timers
-	Software timers with callbacks
-	Used for camera timeout detection, IMU packet timeout and Kalman prediction steps



## Team Member Roles
**Jake Smith** 

My primary responsibilities in this project is creating the web dashboard and handling the USB UART pipeline that feeds data from the base node to the dashboard. I am also responsible for the tracked node which handles accelerometer data and acts as a Bluetooth LE peripheral to the base node. During this I will also be helping with the wireless communication between all of these devices as well as helping others create the drivers for peripherals. 

**Nick Danka**

My responsibility in this project is to design and implement the actuation component. This involves receiving position data to a mobile node and utilising an IK solver to generate servo angles in order for the robotic arm to reach the desired end effector location. It also involves ensuring synchronisation between the base node and actuator to achieve real-time control of the arm.

**Jed Green**

My responsibilities in this project are the Camera Node and base node Kalman filtering. For the camera node I will implement computer vision logic that will detect the position of the tracking wand, package and send that information to the base node. On the base node I will implement the kalman filter that will combine the accelerometer information with the camera's position information. On the base node I will implement communication pipelines to distribute the necessary information to other nodes such as the servo control node. 

## Deliverables and KPIs
The following 5 KPIs define the measurable success criteria for the green-io project. Each KPI is directly tied to a core system requirement and provides concrete threshold for evaluation during the final demo. 

**KPI 1: Wireless device communication** 

All BLE/NUS connections in the network topology must operate reliably during live system operation. The ESP32-CAM, tracked node and servo controller must all maintain a stable connection to the base node. 

**KPI 2: Algorithm Accuracy** 

All four algorithms in the processing pipeline must perform within acceptable bounds during live operation. The colour-based image segmentation and centroid estimation must reliably detect the target object under normal lighting conditions with a detection confidence score above 0.7. The Kalman filter must produce an accurate filtered position estimate and the inverse kinematics must correctly convert the filtered 2D position into valid servo angles. 

**KPI 3: Servo Movement Correctly Mirrors Target**

The robotic arm must accurately replicate the 2D position of the tracking wand within the cameras field of view. Success is defined as the arms position reaching approximately the target position in a minimum of 5 distinct positions. 

**KPI 4: Working Web Dashboard**

The web dashboard must connect to the base node, parse incoming messages and update all panels in real time. The raw vs filtered comparison chart, 2D position tracker and system status panel must all reflect live system state accurately during the demo. 

**KPI 5: Full End to End System Integration**

The complete processing pipeline must operate simultaneously and correctly as an integrated system. All stages must function together continuously without requiring a restart or manual intervention. 
