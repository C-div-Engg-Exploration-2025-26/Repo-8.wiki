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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Activity 3: Morphological Chart</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f9f9f9;
        }

        .table-container {
            width: 100%;
            overflow-x: auto;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: #fff;
            text-align: center;
            font-size: 14px;
        }

        th, td {
            border: 1px solid #7a7a7a;
            padding: 10px;
            vertical-align: middle;
        }

        /* Header Styling */
        thead tr:first-child th {
            background-color: #dcd6f7;
            color: #000;
            font-size: 16px;
            font-weight: bold;
            padding: 12px;
        }

        thead tr:last-child th {
            background-color: #f4ecf7;
            color: #333;
            font-weight: bold;
        }

        /* Column Specific Background Colors */
        td:first-child {
            background-color: #e3daf7; /* Serial No. Column */
            font-weight: bold;
            width: 8%;
        }

        td:nth-child(2) {
            background-color: #fce4ec; /* Subfunctions Column */
            font-weight: bold;
            text-align: left;
            padding-left: 15px;
            width: 16%;
        }

        /* Card styles inside cells */
        .means-card {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            height: 100%;
            min-width: 120px;
        }

        .means-card img {
            max-width: 100px;
            max-height: 70px;
            object-fit: contain;
            margin-bottom: 8px;
            border-radius: 4px;
        }

        .means-title {
            font-size: 13px;
            color: #222;
        }
    </style>
</head>
<body>

<div class="table-container">
    <table>
        <thead>
            <tr>
                <th colspan="6">Activity - 3 : Morphological Chart</th>
            </tr>
            <tr>
                <th>Serial No.</th>
                <th>Subfunctions</th>
                <th>Means 1</th>
                <th>Means 2</th>
                <th>Means 3</th>
                <th>Means 4</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>Detect Steps</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/infrared.jpg" alt="Infrared sensor">
                        <span class="means-title">Infrared sensor</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/lidar.jpg" alt="LiDAR Sensor">
                        <span class="means-title">LiDAR Sensor</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/ultrasonic.jpg" alt="Ultrasonic sensor">
                        <span class="means-title">Ultrasonic sensor</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/camera.jpg" alt="Camera with Image Processing">
                        <span class="means-title">Camera with Image Processing</span>
                    </div>
                </td>
            </tr>

            <tr>
                <td>2</td>
                <td>Move and Climb</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/wheeled.jpg" alt="Wheeled Mechanism">
                        <span class="means-title">Wheeled Mechanism</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/tracked.jpg" alt="Tracked(Tank) Mechanism">
                        <span class="means-title">Tracked(Tank) Mechanism</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/linkage.jpg" alt="Linkage Mechanism">
                        <span class="means-title">Linkage Mechanism</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/tristar.jpg" alt="Tri-Star wheel Mechanism">
                        <span class="means-title">Tri-Star wheel Mechanism (rotating 3-wheel cluster)</span>
                    </div>
                </td>
            </tr>

            <tr>
                <td>3</td>
                <td>Maintain Stability</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/gyro.jpg" alt="Gyroscope sensor">
                        <span class="means-title">Gyroscope sensor</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/accelerometer.jpg" alt="Accelerometer">
                        <span class="means-title">Accelerometer</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/wide-base.jpg" alt="Wide Base Chassis Design">
                        <span class="means-title">Wide Base Chassis Design</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/counterweight.jpg" alt="Counterweight Mechanism">
                        <span class="means-title">Counterweight Mechanism</span>
                    </div>
                </td>
            </tr>

            <tr>
                <td>4</td>
                <td>Control System</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/esp32.jpg" alt="ESP32 Microcontroller">
                        <span class="means-title">ESP32 Microcontroller</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/raspberrypi.jpg" alt="Raspberry Pi">
                        <span class="means-title">Raspberry Pi</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/plc.jpg" alt="PLC">
                        <span class="means-title">PLC (Programmable Logic Controller)</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/stm32.jpg" alt="STM32 Microcontroller">
                        <span class="means-title">STM32 Microcontroller</span>
                    </div>
                </td>
            </tr>

            <tr>
                <td>5</td>
                <td>Power Management</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/li-ion.jpg" alt="Lithium-ion Battery">
                        <span class="means-title">Lithium-ion Battery</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/li-po.jpg" alt="Lithium Polymer Battery">
                        <span class="means-title">Lithium Polymer Battery</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/lead-acid.jpg" alt="Lead Acid Battery">
                        <span class="means-title">Lead Acid Battery</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/solar.jpg" alt="Solar assisted charging system">
                        <span class="means-title">Solar assisted charging system</span>
                    </div>
                </td>
            </tr>

            <tr>
                <td>6</td>
                <td>Safety and Reliability</td>
                <td>
                    <div class="means-card">
                        <img src="path/to/estop.jpg" alt="Emergency Stop Switch">
                        <span class="means-title">Emergency Stop Switch</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/overcurrent.jpg" alt="Overcurrent Protection Circuit">
                        <span class="means-title">Overcurrent Protection Circuit</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/temp-sensor.jpg" alt="Temperature Sensor">
                        <span class="means-title">Temperature Sensor for Motor Protection</span>
                    </div>
                </td>
                <td>
                    <div class="means-card">
                        <img src="path/to/shock.jpg" alt="Shock absorbers">
                        <span class="means-title">Shock absorbers/suspension system</span>
                    </div>
                </td>
            </tr>
        </tbody>
    </table>
</div>

</body>
</html>