<table border="1" cellspacing="0" cellpadding="5">
    <tr>
        <th colspan="3">Activity 1</th>
    </tr>
    <tr>
        <th>TEAM5</th>
        <th>Functions from User Perspective</th>
        <th>Functions from Designer Perspective</th>
    </tr>
    <tr>
        <td>1</td>
        <td>climb steps safely</td>
        <td>Design a stable and lightweight bot</td>
    </tr>
    <tr>
        <td>2</td>
        <td>move smoothly on flat surfaces</td>
        <td>Select high torque motors suitable for climbing</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Detect steps automatically</td>
        <td>Integrate sensors for accurate step detection</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Maintain balance while climbing</td>
        <td>Program the microcontroller for smooth motor control</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Allow easy user control</td>
        <td>Implement proper motor driver circuitry</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Adjust speed as required</td>
        <td>Ensure proper weight distribution for stability</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Stop automatically when an obstacle is detected</td>
        <td>Optimize battery usage for longer operation</td>
    </tr>
    <tr>
        <td>8</td>
        <td>Operate continuously for more than 15 steps</td>
        <td>Test the bot for climbing more than 15 steps</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Provide portability for easy carrying</td>
        <td>Maintain the total cost within Rs.3000</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Improve safety during stair climbing</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Analyze the step dimensions before designing</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Determine the maximum step height capacity</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Calculate required motor torque for climbing</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Minimize power consumption during operation</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Verify system performance through testing</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td>Modify the design based on test results</td>
    </tr>
</table>
## Activity 2 - Function Tree

```mermaid
flowchart TD
    A[Step Climbing Bot]

    A --> B[Detect Steps]
    A --> C[Power Management]
    A --> D[Maintain Stability]
    A --> E[Control System]

    B --> B1[Detect Step Height]
    B1 --> B2[Sense Obstacles]
    B2 --> B3[Respond to Surface Changes]

    C --> C1[Supply Battery Power]
    C1 --> C2[Regulate Voltage]
    C2 --> C3[Minimize Power Consumption]

    D --> D1[Balance Centre of Gravity]
    D1 --> D2[Distribute Weight Evenly]
    D2 --> D3[Reduce Vibration]
    D3 --> D4[Support Multi-Wheel Contact]

    E --> E1[Receive User Commands]
    E1 --> E2[Process Signals Using Microcontroller]
    E2 --> E3[Control Motor Speed]
    E3 --> E4[Adjust Direction]
```
# Activity - 3 : Morphological Chart

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|------------|--------------|----------|----------|----------|----------|
| 1 | Detect Steps | ![](images/infrared.png)<br>Infrared sensor | ![](images/lidar.png)<br>LiDAR Sensor | ![](images/ultrasonic.png)<br>Ultrasonic sensor | ![](images/camera.png)<br>Camera with Image Processing |
| 2 | Move and Climb | ![](images/wheel.png)<br>Wheeled Mechanism | ![](images/tracked.png)<br>Tracked(Tank) Mechanism | ![](images/linkage.png)<br>Linkage Mechanism | ![](images/tristar.png)<br>Tri-Star wheel Mechanism (rotating 3-wheel cluster) |
| 3 | Maintain Stability | ![](images/gyro.png)<br>Gyroscope sensor | ![](images/accelerometer.png)<br>Accelerometer | ![](images/chassis.png)<br>Wide Base Chassis Design | ![](images/counterweight.png)<br>Counterweight Mechanism |
| 4 | Control System | ![](images/esp32.png)<br>ESP32 Microcontroller | ![](images/raspberrypi.png)<br>Raspberry Pi | ![](images/plc.png)<br>PLC (Programmable Logic Controller) | ![](images/stm32.png)<br>STM32 Microcontroller |
| 5 | Power Management | ![](images/lithiumion.png)<br>Lithium-ion Battery | ![](images/lipolymer.png)<br>Lithium Polymer Battery | ![](images/leadacid.png)<br>Lead Acid Battery | ![](images/solar.png)<br>Solar assisted charging system |
| 6 | Safety and Reliability | ![](images/emergency.png)<br>Emergency Stop Switch | ![](images/overcurrent.png)<br>Overcurrent Protection Circuit | ![](images/temperature.png)<br>Temperature Sensor for Motor Protection | ![](images/shock.png)<br>Shock absorbers/suspension system |

<h1 align="center">Activity - 3 : Morphological Chart</h1>

<table border="1" cellspacing="0" cellpadding="10">

<tr>
<th>Serial No.</th>
<th>Subfunctions</th>
<th>Means 1</th>
<th>Means 2</th>
<th>Means 3</th>
<th>Means 4</th>
</tr>

<tr align="center">

<td>1</td>

<td>Detect Steps</td>

<td>
<img src="images/infrared.png" width="150"><br>
Infrared Sensor
</td>

<td>
<img src="images/lidar.png" width="150"><br>
LiDAR Sensor
</td>

<td>
<img src="images/ultrasonic.png" width="150"><br>
Ultrasonic Sensor
</td>

<td>
<img src="images/camera.png" width="150"><br>
Camera with Image Processing
</td>

</tr>

<tr align="center">

<td>2</td>

<td>Move and Climb</td>

<td>
<img src="images/wheel.png" width="150"><br>
Wheeled Mechanism
</td>

<td>
<img src="images/tracked.png" width="150"><br>
Tracked(Tank) Mechanism
</td>

<td>
<img src="images/linkage.png" width="150"><br>
Linkage Mechanism
</td>

<td>
<img src="images/tristar.png" width="150"><br>
Tri-Star wheel Mechanism
</td>

</tr>

<tr align="center">

<td>3</td>

<td>Maintain Stability</td>

<td>
<img src="images/gyro.png" width="150"><br>
Gyroscope Sensor
</td>

<td>
<img src="images/accelerometer.png" width="150"><br>
Accelerometer
</td>

<td>
<img src="images/chassis.png" width="150"><br>
Wide Base Chassis Design
</td>

<td>
<img src="images/counterweight.png" width="150"><br>
Counterweight Mechanism
</td>

</tr>

</table>