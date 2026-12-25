# EV & ADAS Dashboard System

## Project Overview

The **EV & ADAS Dashboard System** is an embedded systems project designed to monitor important Electric Vehicle (EV) parameters and support driver safety through Advanced Driver Assistance System (ADAS) features.

The system displays vehicle information such as speed, battery State of Charge (SOC), driving range, and power efficiency. It also uses ultrasonic sensor-based obstacle detection to support safety alerts such as Forward Collision Warning (FCW), Blind Spot Detection (BSD), and Time-to-Collision (TTC).

The project demonstrates the integration of embedded C programming, microcontroller communication, sensor interfacing, and dashboard simulation.

## Objectives

- Monitor important EV parameters.
- Display battery SOC, speed, range, and power efficiency.
- Detect nearby obstacles using ultrasonic sensors.
- Provide safety alerts through ADAS features.
- Implement fault monitoring using a Finite State Machine (FSM).

## Technologies Used

- **Programming Language:** Embedded C
- **Microcontroller:** STM32
- **Communication Protocol:** UART
- **Sensors:** Ultrasonic Sensors
- **Development Tool:** STM32CubeIDE
- **Simulation Tool:** PICSimLab
- **Monitoring Platform:** ThingsBoard
- **Concepts:** Finite State Machine (FSM), EV Monitoring, ADAS

## Key Features

### 1. EV Parameter Monitoring
- Vehicle speed monitoring.
- Battery State of Charge (SOC) display.
- Driving range monitoring.
- Power and energy efficiency monitoring.

### 2. ADAS Safety Features
- **Forward Collision Warning (FCW):** Provides alerts when an obstacle is detected ahead.
- **Blind Spot Detection (BSD):** Supports detection of obstacles in blind-spot areas.
- **Time-to-Collision (TTC):** Supports collision-risk monitoring.

### 3. Obstacle Detection
- Uses ultrasonic sensors to detect nearby obstacles.
- Provides alerts based on detected distance.

### 4. Fault Detection
- Uses a Finite State Machine (FSM) for fault monitoring.
- Generates alerts when a fault condition is detected.

### 5. Dashboard Monitoring
- Displays vehicle and battery information.
- Provides safety alerts and monitoring information.

## Working Principle

1. The microcontroller receives vehicle and sensor-related inputs.
2. EV parameters such as speed, SOC, range, and power efficiency are monitored.
3. Ultrasonic sensors detect nearby obstacles.
4. The system processes the sensor information and supports FCW, BSD, and TTC alerts.
5. UART communication is used for data transfer.
6. The dashboard displays the monitored information and alerts.
7. FSM-based logic handles fault monitoring.

## Tools and Software

| Tool | Purpose |
|---|---|
| STM32CubeIDE | Embedded C development |
| PICSimLab | Hardware simulation |
| ThingsBoard | Monitoring platform |
| UART | Serial communication |

## Applications

- Electric Vehicle Monitoring Systems
- Smart Vehicle Dashboards
- Driver Assistance Systems
- Embedded Automotive Applications
- Vehicle Safety Monitoring

## Learning Outcomes

- Practical knowledge of Embedded C programming.
- Understanding of STM32 microcontrollers.
- Experience with UART communication.
- Understanding of ultrasonic sensor interfacing.
- Knowledge of FSM-based fault monitoring.
- Exposure to EV monitoring and ADAS concepts.

## Project Domain

**Embedded Systems | Electric Vehicles | Automotive Electronics | ADAS**

## Author

**Jahnavi Senagana**

