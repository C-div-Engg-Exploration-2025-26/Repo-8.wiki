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
<html>
<head>
<title>Morphological Chart</title>

<style>

body{
    font-family: Arial, sans-serif;
    background-color:#d8c8da;
    margin:0;
    padding:0;
}

h1{
    background:#343267;
    color:white;
    text-align:center;
    padding:20px;
    margin:0;
}

table{
    width:100%;
    border-collapse:collapse;
}

th{
    background:#c7c5df;
    color:#2a2448;
    padding:18px;
    font-size:28px;
    border:2px solid #b1abc9;
}

td{
    border:2px solid #b1abc9;
    text-align:center;
    padding:20px;
    background:#dbc8d8;
    font-size:24px;
    color:#34284f;
}

.serial{
    font-size:40px;
    font-weight:bold;
}

.sub{
    font-weight:bold;
    width:200px;
}

.card{
    background:white;
    border-radius:15px;
    padding:15px;
    width:120px;
    margin:auto;
    box-shadow:0px 2px 5px rgba(0,0,0,0.2);
}

.card img{
    width:80px;
    height:80px;
}

.name{
    margin-top:10px;
    font-size:18px;
}

</style>
</head>

<body>

<h1>Activity - 3 : Morphological Chart</h1>

<table>

<tr>
    <th>Serial No.</th>
    <th>Subfunctions</th>
    <th>Means 1</th>
    <th>Means 2</th>
    <th>Means 3</th>
    <th>Means 4</th>
    <th>Means 5</th>
</tr>

<tr>

<td class="serial">1</td>

<td class="sub">
    CAPTURE OBJECT
</td>

<td>
    <div class="card">
        <img src="images/light.png">
    </div>
    <div class="name">Structured Light</div>
</td>

<td>
    <div class="card">
        <img src="images/laser.png">
    </div>
    <div class="name">Laser Triangulation</div>
</td>

<td>
    <div class="card">
        <img src="images/camera.png">
    </div>
    <div class="name">Photogrammetry</div>
</td>

<td>
    <div class="card">
        <img src="images/probe.png">
    </div>
    <div class="name">Contact Probe</div>
</td>

<td>
    <div class="card">
        <img src="images/lidar.png">
    </div>
    <div class="name">LiDAR Distance Sensor</div>
</td>

</tr>

<tr>

<td class="serial">2</td>

<td class="sub">
    PROCESS DATA
</td>

<td>
    <div class="card">
        <img src="images/pc.png">
    </div>
    <div class="name">PC Software</div>
</td>

<td>
    <div class="card">
        <img src="images/cloud.png">
    </div>
    <div class="name">Cloud Processing</div>
</td>

<td>
    <div class="card">
        <img src="images/dsp.png">
    </div>
    <div class="name">Onboard DSP</div>
</td>

<td>
    <div class="card">
        <img src="images/mobile.png">
    </div>
    <div class="name">Handheld Processor</div>
</td>

<td>
    <div class="card">
        <img src="images/gear.png">
    </div>
    <div class="name">Gantry Mechanism</div>
</td>

</tr>

</table>

</body>
</html>