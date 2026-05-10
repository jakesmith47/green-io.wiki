# Green-Io: Data-Fusion Robotic Motion Controller
**Long Title:** ESP32-Cam Vision-Guided XY Robotic Arm with Kalman-Filtered Motion Tracking 

**Group Members:** Jed Green, Jake Smith, Nick Danka 

## Contents
- [Project and Scenario Description](#project-and-scenario-description)
- [Hardware Architecture](#hardware-architecture)
- [Top-Level Software Flowchart](#top-level-software-flowchart)
- [Sensor Integration](#sensor-integration)
- [Wireless Network Communication](#wireless-network-communication)
- [Algorithms](#algorithms)
- [DIKW Pyramid Abstraction](#dikw-pyramid-abstraction)
- [Project Management](#project-management)
- [RTOS Advanced Libraries](#rtos-advanced-libraries)
- [Team Member Roles](#team-member-roles)

## Project and Scenario Description
This project demonstrates a remotely controlled robotic arm. An operator controls the arm by moving a handheld tracking wand in front of a camera. The tracking wand has a brightly coloured surface for the camera to detect. The camera node, an ESP32-Cam, performs image processing to obtain an estimates 2d position of the tracking wand. Rather than sending a video stream or image frames to a computer to perform the image processing, the camera node itself does lightweight image processing and outputs just the position at a timestamp. This reduces system cost and complexity because the system does not require a dedicated PC. However, because the ESP32-Cam is much less powerful than a computer, the image processing rate is limited. As a result the measured position of the wand is only updated periodically rather than continuously.

To improve the motion estimates between camera updates, the tracking want also contains a Seed XIAO nRF52840. This device acts as the tracked node and transmits acceleration data to the base node over Bluetooth. While the camera provides absolute position measurements, the accelerometer provides information about how the wand is moving between those measurements.

The base node combines the camera position data and acceleration data using a Kalman filter. The Kalman filter uses the camera measurements to correct the estimated position, while the acceleration data helps predict how the target moves between camera updates. This produces a smoother and more reliable estimate of the wand’s position than either sensor could provide alone.

The benefit of this architecture is that it avoids the need for an expensive and complex PC-based vision system. Instead, the system uses lightweight, low-cost embedded devices to collect complementary sensor data and combine it into a stable position estimate for controlling the robotic arm.

## Hardware Architecture
![Hardware Diagram](https://github.com/jakesmith47/green-io/wiki/images/hardware-diagram.png?raw=true)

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
* 2D wand's acceleration in the plane normal parallel to the camera's sensor.
* Timestamp of acceleration
* Optional: Gyroscope data to detect if wand has been rotated

**Purpose**
* The constant stream of acceleration data is used in the Kalman estimate phase between camera frames to provide a smoother estimation of the wands position.

## Wireless Network Communication
todo

## Algorithms
todo

## DIKW Pyramid Abstraction
todo

## Project Management
todo

## RTOS Advanced Libraries
todo

## Team Member Roles
todo