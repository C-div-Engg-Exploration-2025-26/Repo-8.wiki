2D sketches of the model

<img width="655" height="566" alt="image" src="https://github.com/user-attachments/assets/cb618956-337f-44f8-9b13-7c32e78815ec" />

<img width="650" height="562" alt="image" src="https://github.com/user-attachments/assets/3bad3720-422f-4094-86cd-0aeea39d4f77" />

<img width="655" height="577" alt="image" src="https://github.com/user-attachments/assets/b8feb837-ff00-4585-8613-7c2803810212" />

<img width="652" height="573" alt="image" src="https://github.com/user-attachments/assets/10544473-0bae-4339-b37c-0695ca841f2f" />

3D parts of the model

<img width="750" height="443" alt="image" src="https://github.com/user-attachments/assets/0513476a-693c-4804-9f0a-84427fcb2d49" />

<img width="640" height="526" alt="image" src="https://github.com/user-attachments/assets/de6a86d2-5472-44d7-8afe-9c1bda1be6e6" />

<img width="447" height="343" alt="image" src="https://github.com/user-attachments/assets/457a88d7-33f7-48bd-97d5-8ffcdf21b289" />

<img width="576" height="413" alt="image" src="https://github.com/user-attachments/assets/0908c99a-4034-42e0-b1cd-4a10b0f27880" />

<img width="421" height="480" alt="image" src="https://github.com/user-attachments/assets/00392f67-e3cd-466f-9694-4e76ae84e7e6" />

<img width="421" height="480" alt="image" src="https://github.com/user-attachments/assets/0039bdcc-2b69-4899-bc30-352b3ea1b3da" />

Assembly 

<img width="617" height="500" alt="image" src="https://github.com/user-attachments/assets/f7507d28-ddc0-4376-a1b0-7fcc91f5da43" />
<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/5db18083-6bcb-485b-ad93-ab784eee8e70" />

## Flow chart
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Robot Stair-Climbing Flowchart</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f7f9fa;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            margin: 0;
        }
        .flowchart-container {
            background-color: #ffffff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            border: 1px solid #e1e4e8;
        }
        text {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            font-size: 12px;
            fill: #333333;
        }
        .title-text {
            font-weight: bold;
            fill: #000000;
        }
        .label-text {
            font-size: 11px;
            font-weight: 600;
            fill: #555555;
        }
        /* Shapes styling */
        rect, polygon, ellipse {
            fill: #ffffff;
            stroke: #333333;
            stroke-width: 1.5;
        }
        /* Connection lines */
        path, line {
            fill: none;
            stroke: #444444;
            stroke-width: 1.5;
        }
    </style>
</head>
<body>

<div class="flowchart-container">
    <svg width="700" height="1550" viewBox="0 0 700 1550">
        <defs>
            <marker id="arrow" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1 L 10 5 L 0 9 z" fill="#444444" />
            </marker>
        </defs>

        <ellipse cx="350" cy="40" rx="50" ry="25" />
        <text x="350" y="44" text-anchor="middle" class="title-text">START</text>
        <path d="M 350 65 L 350 95" marker-end="url(#arrow)" />

        <rect x="260" y="95" width="180" height="40" />
        <text x="350" y="119" text-anchor="middle">Initialize system</text>
        <path d="M 350 135 L 350 165" marker-end="url(#arrow)" />

        <rect x="260" y="165" width="180" height="40" />
        <text x="350" y="189" text-anchor="middle" class="title-text">Move Forward</text>
        <path d="M 350 205 L 350 235" marker-end="url(#arrow)" />

        <polygon points="350,235 430,270 350,305 270,270" />
        <text x="350" y="269" text-anchor="middle">Obstacle</text>
        <text x="350" y="283" text-anchor="middle">Detected?</text>
        
        <path d="M 430 270 L 510 270" marker-end="url(#arrow)" />
        <text x="450" y="262" class="label-text">yes</text>
        <path d="M 350 305 L 350 345" marker-end="url(#arrow)" />
        <text x="358" y="325" class="label-text">no</text>

        <rect x="510" y="250" width="140" height="50" />
        <text x="580" y="272" text-anchor="middle">Stop motors</text>
        <text x="580" y="287" text-anchor="middle">Wait/Change direction</text>
        
        <path d="M 580 250 L 580 185 L 450 185" marker-end="url(#arrow)" />

        <polygon points="350,345 430,380 350,415 270,380" />
        <text x="350" y="379" text-anchor="middle">Step</text>
        <text x="350" y="393" text-anchor="middle">detected?</text>
        
        <path d="M 270 380 L 210 380 L 210 185 L 250 185" marker-end="url(#arrow)" />
        <text x="235" y="372" class="label-text">no</text>
        <path d="M 350 415 L 350 455" marker-end="url(#arrow)" />
        <text x="358" y="435" class="label-text">yes</text>

        <rect x="250" y="455" width="200" height="40" />
        <text x="350" y="474" text-anchor="middle">Stop and align robot</text>
        <text x="350" y="489" text-anchor="middle">with step</text>
        <path d="M 350 495 L 350 535" marker-end="url(#arrow)" />

        <rect x="250" y="535" width="200" height="40" />
        <text x="350" y="559" text-anchor="middle">Activate climbing mechanism</text>
        <path d="M 350 575 L 350 615" marker-end="url(#arrow)" />

        <rect x="250" y="615" width="200" height="45" />
        <text x="350" y="637" text-anchor="middle">Lift front wheels using</text>
        <text x="350" y="652" text-anchor="middle">linkage mechanism</text>
        <path d="M 350 660 L 350 700" marker-end="url(#arrow)" />

        <polygon points="350,700 440,740 350,780 260,740" />
        <text x="350" y="739" text-anchor="middle">Front wheel</text>
        <text x="350" y="754" text-anchor="middle">on step?</text>
        
        <path d="M 260 740 L 160 740" marker-end="url(#arrow)" />
        <text x="210" y="732" class="label-text">no</text>
        <path d="M 350 780 L 350 820" marker-end="

## circuit diagram

<img width="1173" height="407" alt="image" src="https://github.com/user-attachments/assets/78bb7243-f693-41f0-bbe5-c87022fe793e" />

