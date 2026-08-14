# Smart Dustbin with Ultrasonic Sensor and Servo

An Arduino-based contactless smart dustbin that uses an ultrasonic sensor to detect a nearby object and a servo motor to automate the lid.

## Project Overview

The project report describes a system built with:

- Arduino UNO
- Ultrasonic sensor (HC-SR04)
- Servo motor
- Power supply
- Jumper wires
- USB cable

The ultrasonic sensor measures distance. When an object is detected within the configured threshold, the Arduino controls the servo motor to open and then close the lid.

## Folder Structure

```text
smart-dustbin/
├── src/
│   └── smart_dustbin.ino
├── images/
│   ├── university_title_page.png
│   ├── circuit_diagram.png
│   ├── project_setup_1.png
│   └── project_setup_2.png
├── docs/
│   └── IIOT-mini-project-report.docx
├── README.md
└── .gitignore
```

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| Ultrasonic TRIG | D5 |
| Ultrasonic ECHO | D6 |
| Servo signal | D9 |

## Working

1. The ultrasonic sensor detects an object within the configured range.
2. Three distance readings are taken and averaged.
3. If the average distance is 20 cm or less, the servo is activated.
4. The lid remains in the programmed position for about 3.5 seconds.
5. The servo then moves to the programmed closing position and is detached.

## Software

- Arduino IDE
- Arduino `Servo` library

## How to Run

1. Install Arduino IDE.
2. Open `src/smart_dustbin.ino`.
3. Select **Arduino UNO** as the board.
4. Select the correct COM port.
5. Connect the ultrasonic sensor and servo according to the project connections.
6. Upload the sketch.
7. Open Serial Monitor at 9600 baud if serial monitoring is required.

## Project Documentation

The original mini-project report is included in `docs/`.

The circuit diagram and project setup photographs extracted from the report are included in `images/`.

## Result

The report states that the smart dustbin opened and closed its lid in response to proximity detection in over 95% of trials.

## Note

This repository preserves the implementation/code and project description from the supplied mini-project report. The report also mentions possible future enhancements such as IoT-based monitoring, notifications, LED indicators, and garbage-level monitoring.
