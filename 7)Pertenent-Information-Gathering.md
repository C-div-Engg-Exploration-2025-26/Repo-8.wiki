---
layout: default
title: Step Climbing Robot
---

# Step Climbing Robot Using Rocker-Bogie Mechanism

## Introduction

The Step Climbing Robot is designed to traverse uneven terrain and climb obstacles that conventional wheeled robots cannot easily overcome. The robot uses a Rocker-Bogie suspension mechanism, originally developed for planetary rovers, which provides excellent stability and obstacle-climbing capability.

The system is powered by six DC geared motors and controlled using an ESP32 microcontroller. The Rocker-Bogie mechanism distributes the load evenly across all wheels, allowing the robot to climb steps and rough surfaces while maintaining balance.

---

# Need Statement

Design and develop a step-climbing robot capable of navigating uneven terrain and climbing obstacles using a Rocker-Bogie suspension mechanism while maintaining stability, mobility, and efficient power consumption.

---

# Objectives

- Design a Rocker-Bogie suspension system.
- Enable step-climbing capability.
- Maintain robot stability on rough terrain.
- Minimize overall robot weight.
- Select suitable motors based on torque calculations.
- Ensure reliable operation through proper safety factors.

---

# Components Used

| Sl.No | Component | Purpose |
|---------|-----------|----------|
| 1 | Wheels | Structural support and movement |
| 2 | Chassis / Frame | Robot body structure |
| 3 | Motor Mounts | Motor support and alignment |
| 4 | Links / Arms | Rocker-Bogie mechanism |
| 5 | DC Geared Motors | Motion generation |
| 6 | Motor Driver Module | Motor control |
| 7 | ESP32 Microcontroller | Control and processing |
| 8 | Battery Pack | Power supply |
| 9 | Bluetooth Module | Wireless communication |
| 10 | Jumper Wires | Electrical connections |
| 11 | Switch | ON/OFF control |

---

# Working Principle

The Rocker-Bogie mechanism consists of two rocker arms connected to bogie links. Each side of the robot has three wheels driven by DC geared motors.

When the front wheel encounters an obstacle, the rocker arm rotates upward, lifting the wheel over the obstacle. The bogie mechanism then distributes the load among the remaining wheels, ensuring continuous ground contact and maintaining stability.

The ESP32 controller sends commands to the motor drivers, which regulate the speed and direction of the DC motors. The robot can be controlled wirelessly using Bluetooth communication.

---

# Design Calculations

## 1. Acrylic Volume Calculation

### Base Plate

Dimensions:

- Length = 150 mm
- Width = 150 mm
- Thickness = 3 mm

```text
V = 150 × 150 × 3
  = 67,500 mm³
```

---

### One Rocker Side

```text
Total Length

150 + 140 + 86 + 65
= 441 mm

Volume

441 × 20 × 3
= 26,460 mm³
```

Two Rockers:

```text
2 × 26,460
= 52,920 mm³
```

---

### One Bogie Side

```text
75 + 75
= 150 mm

Volume

150 × 20 × 3
= 9,000 mm³
```

Two Bogies:

```text
2 × 9,000
= 18,000 mm³
```

---

### Total Acrylic Volume

```text
67,500 + 52,920 + 18,000
= 138,420 mm³
```

Convert to cubic meters:

```text
138,420 × 10⁻⁹
= 0.00013842 m³
```

---

## 2. Acrylic Mass

Density of Acrylic:

```text
ρ = 1190 kg/m³
```

Mass:

```text
m = ρV

m = 1190 × 0.00013842

m = 0.165 kg
```

### Result

**Acrylic Frame Mass = 0.165 kg**

---

## 3. Estimated Total Robot Mass

| Component | Mass (kg) |
|------------|------------|
| Acrylic Frame | 0.165 |
| 6 DC Motors | 0.600 |
| 6 Wheels | 0.180 |
| ESP32 + Drivers + Wiring | 0.150 |
| Total | 1.095 |

```text
Total Mass = 1.095 kg
```

---

## 4. Weight Calculation

```text
W = mg

W = 1.095 × 9.81

W = 10.74 N
```

---

## 5. Wheel Torque Required

Wheel Diameter:

```text
D = 100 mm = 0.1 m
```

Formula:

```text
T = (mgD)/2
```

Calculation:

```text
T = (1.095 × 9.81 × 0.1)/2

T = 0.537 Nm
```

---

## 6. Torque Required Per Motor

```text
Tmotor = 0.537 / 6

Tmotor = 0.0895 Nm
```

---

## 7. Motor Selection

Conversion:

```text
1 kg-cm = 0.0981 Nm
```

Available Motor Torque:

```text
4.2 × 0.0981

= 0.412 Nm
```

Selected Motor:

- 30 RPM DC Gear Motor
- 45 RPM DC Gear Motor

---

## 8. Factor of Safety

```text
FoS = Available Torque / Required Torque

FoS = 0.412 / 0.0895

FoS = 4.60
```

Since FoS > 1, the selected motor can safely drive the robot.

---

# Results

| Parameter | Value |
|------------|--------|
| Acrylic Volume | 138,420 mm³ |
| Acrylic Mass | 0.165 kg |
| Total Robot Mass | 1.095 kg |
| Weight | 10.74 N |
| Total Torque Required | 0.537 Nm |
| Torque Per Motor | 0.0895 Nm |
| Available Motor Torque | 0.412 Nm |
| Factor of Safety | 4.60 |

---

# Advantages

- Excellent obstacle climbing capability
- High stability
- Better terrain adaptability
- Simple mechanical design
- Low maintenance

---

# Applications

- Search and Rescue Robots
- Planetary Exploration Rovers
- Military Surveillance
- Industrial Inspection
- Agricultural Robots

---

# Future Scope

- Autonomous navigation using sensors
- Obstacle detection using LiDAR
- GPS-based navigation
- Camera-based remote monitoring
- AI-powered terrain adaptation

---

# Conclusion

The Rocker-Bogie Step Climbing Robot was successfully designed and analyzed. The calculated torque requirement is well within the capacity of the selected DC geared motors. The obtained Factor of Safety of 4.60 confirms the reliability of the design. The robot is capable of climbing obstacles while maintaining stability and efficient load distribution, making it suitable for rough terrain applications.