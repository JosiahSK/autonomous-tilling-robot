# System Architecture

## Overview

The Autonomous Tilling Robot is structured into three functional layers, each independently testable and modular.

---

## Layer 1 - Perception

| Sensor | Data | Frequency |
|--------|------|-----------|
| RPLiDAR A1 | 360 laser scan (30 tilted) | 10 Hz |
| NEO-6M GPS | Latitude, Longitude | 1 Hz |
| IMU (MPU-6050) | Acceleration, Gyroscope | 50 Hz |
| Wheel Encoders | Tick count -> odometry | 20 Hz |

---

## Layer 2 - Processing (Raspberry Pi 4B)

ROS 2 Humble running on Raspberry Pi 4B as the central brain.

Responsibilities:
- Sensor data fusion (EKF planned)
- - Obstacle detection from LiDAR scan
  - - GPS waypoint tracking
    - - Path planning and navigation commands
      - - Communication with actuation layer via serial
       
        - ---

        ## Layer 3 - Actuation (ESP32)

        The ESP32 receives /cmd_vel commands from ROS 2 via serial.

        | Actuator | Controller | Function |
        |----------|-----------|----------|
        | Drive motor | L298N | Forward / backward / stop |
        | Steering | Servo | Direction control |
        | Throttle | MG995 servo | Engine RPM |
        | Linear actuator | 12V actuator | Raise / lower tilling blades |

        ---

        ## Communication Interfaces

        | Interface | Used Between | Protocol |
        |-----------|-------------|----------|
        | USB/UART | RPi <-> LiDAR | UART 115200 |
        | UART | RPi <-> GPS | NMEA @ 9600 |
        | I2C | RPi <-> IMU | I2C 400kHz |
        | Serial | RPi <-> ESP32 | UART 115200 |
        | GPIO | ESP32 <-> L298N | PWM |
        
