# Pertinent Information Gathering

## Overview

Before designing the Step Climbing Robot, information was gathered regarding the mechanical and electrical components required for implementing the Rocker-Bogie mechanism. The study focused on understanding the working principles of various subsystems, their functions, and their contribution to the overall performance of the robot.

The collected information helped in selecting appropriate components for mobility, structural support, control, power management, and wireless communication.

---

## Components and Working Principles

| Sl. No | Component / Part | Working Principle | Category | Reference Link |
|---------|-----------------|-------------------|----------|---------------|
| 1 | Wheels | Provide structural support and enable rolling motion for robot movement. | Mechanical | https://www.youtube.com/@MechanicalDesignB/shorts |
| 2 | Chassis / Frame | Acts as the primary structure supporting all robot components. | Mechanical | https://www.youtube.com/@NevonProjectsOfficialv |
| 3 | Motor Mounts | Ensure proper motor alignment and secure motor placement. | Mechanical | https://www.youtube.com/@NevonProjectsOfficialv |
| 4 | Links / Arms | Form the Rocker-Bogie suspension mechanism and distribute load. | Mechanical | https://www.youtube.com/@NevonProjectsOfficialv |
| 5 | DC Geared Motors | Convert electrical energy into mechanical rotational motion. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 6 | Motor Driver Module (L298N) | Controls motor speed and direction using PWM signals. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 7 | ESP32 Microcontroller | Processes control signals and executes robot commands. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 8 | Battery Pack (Li-ion / Li-Po) | Supplies electrical power to the complete system. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 9 | Bluetooth Module | Enables wireless communication between user and robot. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 10 | Jumper Wires | Establish electrical connections between components. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |
| 11 | Switch | Provides manual ON/OFF control of the system. | Electrical | https://www.youtube.com/@NevonProjectsOfficialv |

---

## Mechanical Components Study

### Wheels
The wheels provide traction and support the weight of the robot. They are responsible for transmitting motor torque to the ground, enabling movement and obstacle climbing.

### Chassis / Frame
The chassis serves as the main structural framework of the robot. It supports all mechanical and electrical components while maintaining rigidity and stability.

### Motor Mounts
Motor mounts securely hold the DC geared motors in position and ensure proper alignment with the wheels.

### Rocker-Bogie Links
The rocker and bogie links form the suspension mechanism. They distribute the load across multiple wheels and allow the robot to climb obstacles without losing stability.

---

## Electrical Components Study

### DC Geared Motors
DC geared motors provide the driving force required for robot locomotion. The gearbox increases torque while reducing speed, making them suitable for climbing applications.

### Motor Driver Module (L298N)
The motor driver acts as an interface between the microcontroller and motors. It supplies the required current and controls motor direction and speed.

### ESP32 Microcontroller
The ESP32 serves as the brain of the robot. It processes control inputs, communicates with peripherals, and executes movement commands.

### Battery Pack
A rechargeable Li-ion or Li-Po battery supplies power to the motors, controller, and communication modules.

### Bluetooth Module
The Bluetooth module allows wireless control of the robot through a smartphone or other Bluetooth-enabled device.

### Jumper Wires
Jumper wires provide reliable electrical connections among electronic components.

### Switch
The switch enables safe power management by allowing the user to turn the robot ON or OFF.

---

## Information Sources

### Mechanical Design Reference
- https://www.youtube.com/@MechanicalDesignB/shorts

### Rocker-Bogie and Robot Development Reference
- https://www.youtube.com/@NevonProjectsOfficialv

---

## Outcome of Information Gathering

Based on the information collected:

- A Rocker-Bogie mechanism was selected for obstacle climbing.
- Six DC geared motors were chosen for independent wheel drive.
- ESP32 was selected as the controller due to its processing capability and wireless communication support.
- L298N motor driver was selected for motor control.
- Acrylic material was chosen for the chassis because of its lightweight and ease of fabrication.
- A battery-powered system was selected to ensure portability and autonomous operation.

The gathered information provided the foundation for the design, component selection, and performance calculations of the Step Climbing Robot.