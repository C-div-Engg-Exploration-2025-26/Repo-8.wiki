# Step-Climbing Robot: Concept Generation

This repository contains the initial concept designs for a specialized robot designed to navigate and climb steps. Below is a detailed breakdown and comparison of the two proposed design concepts.

---

## Design Overviews

![Robot Designs](image_599c48.jpg)

### 1. Design 1: Legged Mechanism
This concept utilizes a mechanical legged system to physically step up and over obstacles like stairs. It relies on heavy-duty industrial components for high torque and stability.

* **Mobility System:** Legged mechanism (articulated limbs)
* **Controller:** PLC (Programmable Logic Controller)
* **Power Source:** Lead-Acid Battery
* **Sensors:** Ultrasonic Sensor & Temperature Sensor

### 2. Design 2: Tri-Star Wheeled System
This concept features a "Tri-Star" (three-wheeled cluster) configuration that rotates to roll up stairs smoothly. It focuses on a lighter, more agile, and modern electronics setup.

* **Mobility System:** Tri-Star Wheels
* **Controller:** ESP32 Microcontroller
* **Power Source:** Li-Po (Lithium-Polymer) Battery
* **Sensors:** Ultrasonic Sensor

---

## Component Comparison

| Feature / Component | Design 1 (Legged) | Design 2 (Tri-Star) |
| :--- | :--- | :--- |
| **Locomotion Type** | Articulated Legs | Rotating Tri-Star Wheel Clusters |
| **Brain / MCU** | Industrial PLC | ESP32 Microcontroller (Wi-Fi/Bluetooth enabled) |
| **Battery Type** | Lead-Acid (Heavy, High Capacity) | Li-Po (Lightweight, High Discharge Rate) |
| **Sensory Input** | Ultrasonic + Temperature | Ultrasonic |
| **Target Terrains** | Steep, irregular steps | Standardized stairs and rough terrain |

---

## Pros & Cons Analysis

### Design 1: Legged Mechanism
> **Pros:** Excellent at handling highly irregular step heights; industrial PLC offers high reliability and noise immunity.
>
> **Cons:** Very heavy due to the lead-acid battery; complex mechanical linkages increase the risk of physical failure; slower traversal speed.

### Design 2: Tri-Star Wheeled System
> **Pros:** Much smoother and faster climbing transition; lightweight chassis; ESP32 allows for easy wireless remote control and IoT integration.
>
> **Cons:** Limited by the fixed geometry of the Tri-Star wheel size (cannot climb steps larger than the radius of the wheel cluster).