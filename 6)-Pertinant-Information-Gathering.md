# Calculations

## 1. Acrylic Volume Calculation

### A) Base Plate

**Dimensions:** 150 mm × 150 mm × 3 mm

**Volume**

```text
V = 150 × 150 × 3
  = 67,500 mm³
  = 6.75 × 10⁻⁵ m³
```

---

### B) One Rocker Side

**Total Length**

```text
150 + 140 + 86 + 65 = 441 mm
```

**Volume**

```text
V = 441 × 20 × 3
  = 26,460 mm³
```

**Two Rockers**

```text
2 × 26,460 = 52,920 mm³
```

---

### C) One Bogie Side

**Two Links**

```text
75 + 75 = 150 mm
```

**Volume**

```text
V = 150 × 20 × 3
  = 9,000 mm³
```

**Two Bogies**

```text
2 × 9,000 = 18,000 mm³
```

---

## Total Acrylic Volume

```text
Vtotal = 67,500 + 52,920 + 18,000
       = 138,420 mm³
```

### Convert to Cubic Metres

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

**Acrylic Structure Weight = 0.165 kg (165 g)**

---

## 3. Estimated Total Robot Mass

| Component | Mass (kg) |
|------------|------------|
| Acrylic Frame | 0.165 |
| 6 DC Motors | 0.600 |
| 6 Wheels | 0.180 |
| ESP32 + Drivers + Wiring | 0.150 |
| **Total** | **1.095** |

```text
Total Mass = 1.095 kg
```

---

## 4. Weight

Formula:

```text
W = mg
```

Calculation:

```text
W = 1.095 × 9.81
  = 10.74 N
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
  = 0.537 Nm
```

---

## 6. Torque Required Per Motor

For 6 motors:

```text
Tmotor = 0.537 / 6
       = 0.0895 Nm
```

---

## 7. DC Motor Selection

Conversion:

```text
1 kg-cm = 0.0981 Nm
```

For a 45 RPM Motor:

```text
Tavailable = 4.2 × 0.0981
           = 0.412 Nm
```

### Selected Motor

- 30 RPM DC Gear Motor
- 45 RPM DC Gear Motor

Available Torque:

```text
0.412 Nm
```

---

## 8. Factor of Safety (FoS)

Formula:

```text
FoS = Available Torque / Required Torque
```

Calculation:

```text
FoS = 0.412 / 0.0895
    = 4.60
```

### Conclusion

Since:

```text
FoS > 1
```

The selected motor is more than capable of driving the robot.

---

# Final Results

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

## Final Conclusion

The robot has an estimated mass of **1.095 kg**. The required torque per motor is **0.0895 Nm**, while the selected motor provides **0.412 Nm**. The resulting **Factor of Safety (FoS) is 4.60**, indicating that the chosen motor is sufficient for reliable operation.