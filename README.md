# Arduino Autonomous Road Mapping Robot

## 📌 Project Description

An Arduino-based autonomous road mapping robot designed to detect obstacles, scan the surrounding environment using an ultrasonic sensor and servo motor, avoid obstacles, and generate a 2D map using Python.

## 🎯 Objectives

- Develop an autonomous mobile robot.
- Detect obstacles using an ultrasonic sensor.
- Scan the surroundings using a servo motor.
- Perform obstacle avoidance.
- Collect distance measurements.
- Visualize the detected environment as a 2D map.

## 🛠️ Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- Servo Motor
- DC Motors
- Motor Driver
- Robot Chassis
- Wheels
- Battery
- Jumper Wires
- Breadboard

## 💻 Software Used

- Arduino IDE
- Python
- Tinkercad / Proteus

## ⚙️ Working Principle

The ultrasonic sensor measures the distance between the robot and nearby obstacles. The sensor is mounted on a servo motor, which rotates to scan different directions.

The Arduino processes the distance measurements and controls the movement of the robot. When an obstacle is detected, the robot changes its direction to avoid collision.

The collected distance data can be processed using Python to generate a 2D representation of the surrounding environment.

## 🔄 System Flow

1. Start the robot.
2. Initialize the ultrasonic sensor and servo motor.
3. Move the robot forward.
4. Measure the distance to obstacles.
5. Rotate the servo to scan different directions.
6. Compare the measured distances.
7. Detect obstacles.
8. Change the robot's direction if required.
9. Collect mapping data.
10. Visualize the environment using Python.

## 📁 Project Structure

```text
Arduino-Autonomous-Road-Mapping-Robot/
│
├── Arduino_Code/
│   └── road_mapping_robot.ino
│
├── Python/
│   └── map_visualization.py
│
├── Circuit_Diagram/
│   └── circuit.png
│
├── Images/
│   └── robot.jpg
│
└── README.md
