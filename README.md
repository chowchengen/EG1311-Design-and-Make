# EG1311: Design and Make — B17 Team 6

**National University of Singapore**
**AY 2022/2023 Semester 1**

A robot designed to autonomously navigate an obstacle course and launch a ball over a 30 cm wall using a servo-driven catapult.

---

## Project Overview

The robot had to fit within a **30 cm × 30 cm × 30 cm** constraint and complete the following:

1. Overcome a **3 cm × 3 cm bump**
2. Climb a **10 cm high ramp** (~30°)
3. Stop **within 5 cm** of a wall
4. Launch a ping pong ball **over a 30 cm wall**

---

## Hardware

| Component | Purpose |
|---|---|
| Arduino Uno | Microcontroller |
| HC-SR04 Ultrasonic Sensor | Wall distance detection |
| L293D Motor Driver IC | Controls 4 DC motors |
| 4× DC Gearbox Motors | Drive wheels |
| Servo Motor | Catapult actuation |
| 9V Battery | Power supply |
| Acrylic base (15 cm × 20 cm) | Robot chassis |
| Acrylic wheels (10 cm diameter) | High durability vs cardboard |
| Anti-slip foam mat | Wrapped around wheels for traction |

### Pin Mapping

| Pin | Function |
|---|---|
| 2 | Servo motor |
| 3 | Motor 4 |
| 4 | Motor 3 |
| 5 | Motor 2 |
| 6 | Motor 1 |
| 12 | HC-SR04 ECHO |
| 13 | HC-SR04 TRIG |

---

## Software

### [`arduino/robot_controller.ino`](arduino/robot_controller.ino)

The robot uses the HC-SR04 ultrasonic sensor to continuously measure distance to the wall. When it detects it is within **10 cm**, all four motors stop and the servo fires the catapult to launch the ball.

**Logic:**
```
distance < 10 cm  →  stop motors, servo.write(90)  [fire catapult]
distance ≥ 10 cm  →  run motors,  servo.write(0)   [drive forward]
```

**Dependencies:**
- `Servo.h` (built-in Arduino library)

---

## Circuit

Wiring designed in TinkerCAD:

![Wiring Diagram](circuit/wiring_diagram.png)

---

## CAD Design

### 3D Renders

| Front View | Top View |
|---|---|
| ![Front](cad/renders/front_view.png) | ![Top](cad/renders/top_view.png) |

| Side-Front View | Side View |
|---|---|
| ![Side-Front](cad/renders/side_front_view.png) | ![Side](cad/renders/side_view.png) |

### Technical Drawings (2D, all dimensions in mm)

| Body | Wheel |
|---|---|
| ![Body Drawing](cad/technical_drawings/body.png) | ![Wheel Drawing](cad/technical_drawings/wheel.png) |

**Body:** 200 mm × 150 mm acrylic base with 4 motor cutouts (25 mm spacing)
**Wheel:** R50 mm (100 mm diameter), 3.45 mm axle hole radius

---

## Photos

| Front | Top |
|---|---|
| ![Front](photos/front_view.jpeg) | ![Top](photos/top_view.jpeg) |

| Side-Front | Side |
|---|---|
| ![Side-Front](photos/side_front_view.png) | ![Side](photos/side_view.png) |

---

## Design Evolution

### Prototype Issues & Solutions

| Issue | Solution |
|---|---|
| Cardboard base too weak for servo + catapult weight | Switched to acrylic base with cutouts to reduce weight |
| Wheels slipping on ramp | Added anti-slip foam mat around wheel circumference |
| Long catapult arm (30 cm) — servo torque insufficient to overcome arm moment | Shortened arm to 17 cm, elevated servo mount by 17 cm |
| Ball falling out of prototype box holder | Redesigned to cone-shaped holder (ice cream sticks + masking tape) |
| Robot stopping too far from wall | Tuned distance threshold in Arduino code |

### Material Comparison

| Property | Cardboard | Acrylic | Polypropylene |
|---|---|---|---|
| Weight | Low | High | Medium |
| Durability | Low | High | Medium |
| Strength | Low | High | Low |

---

## CAD Model References

- DC motor: https://grabcad.com/library/dc-motor-gearbox-motor-dc-kuning-1
- Servo motor: https://grabcad.com/library/rc-servo-6
- Breadboard: https://grabcad.com/library/breadboard-23
- Ultrasonic sensor (HC-SR04): https://grabcad.com/library/ultrasonic-sensor-hc-sr04-5
- 9V battery: https://grabcad.com/library/hw-battery-9v-1/details?folder_id=12816545
- All other designs are original.

---

## Full Report

The complete project report is available as [`EG1311_Report.pdf`](EG1311_Report.pdf).
