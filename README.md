# VestGuard: Design and Implementation of a Smart Vest for Intelligent Fall Detection

**Capstone project · B.Tech Computer Science & Engineering (AI & DS)**
**Government Hydro Engineering College, Bandla, Bilaspur (H.P.)**, affiliated with Himachal Pradesh Technical University, Hamirpur
Academic year 2026 · 6th semester · Team project led by **Arpit Awasthi** · Mentor: **Er. Ravi Kumar**

![Capstone project title slide](images/01-title.jpg)

## Demo

![VestGuard demo: the vest detects a fall and the caregiver's phone shows the alert](images/demo-preview.gif)

▶️ **Watch the full demo video:** [demo/VestGuard_demo.mp4](demo/VestGuard_demo.mp4)

## Overview

VestGuard is a wearable smart vest that detects when an elderly person falls and alerts a caregiver in real time. The wearer does not need to press any button. Motion sensors inside the vest track body movement and posture, a microcontroller on the vest decides whether a fall has happened, and the alert goes out through a buzzer on the vest and a notification on the caregiver's phone.

The project uses a **dual-mode detection approach**: one mode catches sudden, high-impact falls, and the other catches slow collapses and faints, which simple threshold systems often miss.

## The problem

Falls are a leading cause of serious injury among elderly people, and many live alone. The real danger is often not the fall itself but the **delay in getting help**: a person who cannot get up may lie on the floor for a long time before anyone notices.

Existing options have clear gaps:

- **Smartwatches and phones** miss many falls and raise false alarms during normal activities.
- **Wrist bands and panic buttons** need the person to be conscious and able to press them.
- **Camera-based systems** raise privacy concerns at home.

A vest sits on the torso, close to the body's centre of mass, so it can sense posture and impact more reliably while staying hidden under clothing.

![Problem statement](images/03-problem-statement.jpg)

## How the system works

![System work flow](images/04-system-workflow.jpg)

1. **Sensing:** inertial sensors in the vest continuously measure acceleration and rotation while the person goes about daily activities.
2. **Processing:** an ESP32-S3 microcontroller on the vest analyses the motion data in real time.
3. **Decision:** the system decides whether a fall has occurred, separating hard falls and soft falls from normal activity such as sitting or lying down on purpose.
4. **Alert:** on a fall, a buzzer on the vest sounds and the caregiver gets a notification on their phone.
5. **Response:** the caregiver checks on the person and arranges help if needed.

### Main components

| Component | Purpose |
|---|---|
| ESP32-S3 microcontroller | On-vest processing and Wi-Fi communication |
| MPU6050 (accelerometer + gyroscope) | Posture and movement tracking |
| ADXL345 accelerometer | Impact and fall sensing |
| Buzzer | Local emergency alarm |
| Li-ion battery with charging and power modules | Portable power |

### Sensor connection diagrams

During the design phase the team studied how different sensor modules connect to the ESP32-S3, to decide which sensors to use in the vest. The final capstone prototype uses the MPU6050 and ADXL345 motion sensors with a buzzer; the other modules (heart-rate, temperature, microphone, speaker) are candidates for future health-monitoring features.

| | |
|---|---|
| ![ESP32-S3 with MPU9250 IMU](images/sensor-connections/esp32-mpu9250-imu.jpg) **Motion sensor (IMU)** | ![ESP32-S3 with buzzer](images/sensor-connections/esp32-buzzer.jpg) **Buzzer alarm** |
| ![ESP32-S3 with heartbeat sensor](images/sensor-connections/esp32-heartbeat-sensor.jpg) **Heartbeat pulse sensor** | ![ESP32-S3 with temperature sensor](images/sensor-connections/esp32-temperature-sensor.jpg) **Temperature probe** |
| ![ESP32-S3 with flex sensor](images/sensor-connections/esp32-flex-sensor.jpg) **Flex sensor** | ![ESP32-S3 with microphone](images/sensor-connections/esp32-microphone.jpg) **Microphone** |
| ![ESP32-S3 with PAM8403 amplifier and speaker](images/sensor-connections/esp32-pam8403-speaker.jpg) **Amplifier and speaker** | |

## Testing

The prototype was tested in **135 trials**. These covered real fall scenarios and everyday activities that must *not* trigger an alarm. All trials were done by young volunteers, with falls only onto safety mats.

| Category | Examples | Trials |
|---|---|---|
| Hard falls | Forward, sideward and backward falls | 30 |
| Soft falls | Slow collapse, faint and slump | 25 |
| Daily activities | Walking, sitting, bending, stairs, intentional lying | 40 |
| High-intensity activities | Running, jumping, rapid sit-to-stand, stumbling | 40 |
| **Total** | | **135** |

![Experimental activity categories](images/05-test-activities.jpg)

**Fall tests:** forward, backward and to each side, onto mats.

![Fall tests: forward, right side, backward and left side falls](images/10-fall-tests.jpg)

**Daily activities** that must not trigger an alarm: squatting, sleeping, sitting and walking.

![Daily activity tests: squatting, sleeping, sitting and walking](images/11-daily-activity-tests.jpg)

## Results

| Mode | Scenario | Trials | Detected | Detection rate |
|---|---|---|---|---|
| **Hard-fall detection** (impact based) | Forward falls | 10 | 10 | 100% |
| | Sideward falls | 10 | 8 | 80% |
| | Backward falls | 10 | 8 | 80% |
| | **Total** | **30** | **25** | **86.6%** |
| **Soft-fall and faint detection** (transition based) | Slow soft collapse | 15 | 12 | 80.0% |
| | Faint / slump events | 10 | 7 | 70.0% |
| | **Total** | **25** | **19** | **76.0%** |

**Key findings**

- Hard falls were detected reliably, especially forward falls (10 of 10).
- The soft-fall mode caught gradual collapses and faints that simple threshold systems miss.
- Daily activities and high-intensity movements such as running and jumping did not trigger false fall alarms.
- One hard fall was missed because the vest rotated partly during the impact, which lowered the sensed impact below the detection level.

![Detection performance](images/06-results.jpg)

![Discussion](images/07-discussion.jpg)

## Conclusion and future work

The capstone produced a working wearable prototype that detects both hard and soft falls in real time, alerts caregivers immediately, and keeps false alarms low during everyday activity.

Planned improvements:

- AI/ML-based adaptive fall detection
- GPS and GSM alerts for use outside the home
- Heart-rate and SpO₂ monitoring
- Longer battery life and a lighter, more compact vest
- Cloud analytics and large-scale real-world testing

![Conclusion and future work](images/08-conclusion-future-work.jpg)

## Team

| Member | |
|---|---|
| **Arpit Awasthi** | Team leader |
| **Ashutosh Sharma** | Team Member {Helped design the circuit and the structure of the vest} |
| Abhishek Kumar | Team member |
| Neelaksh Thakur | Team member |
| Yogit | Team member |

**Mentor:** Er. Ravi Kumar, Assistant Professor, CSE, Government Hydro Engineering College, Bandla, Bilaspur (H.P.)

## About this repository

This repository documents the **capstone version** of the project for academic and portfolio purposes. It contains the presentation, test photos, results and a demo video. The firmware, app, circuit design and detection method are not included here.

The project was taken further by the team lead in a later version. See **[ArpitAwasthi2411/VestGuard](https://github.com/ArpitAwasthi2411/VestGuard)** for the latest work.

## Files

| File | Contents |
|---|---|
| [docs/VestGuard_Capstone_Presentation.pptx](docs/VestGuard_Capstone_Presentation.pptx) | Capstone presentation (PowerPoint) |
| [docs/VestGuard_Capstone_Presentation.pdf](docs/VestGuard_Capstone_Presentation.pdf) | Same presentation as PDF |
| [demo/VestGuard_demo.mp4](demo/VestGuard_demo.mp4) | Demo video |
| [images/](images/) | Slides and test photos |
| [images/09-references.jpg](images/09-references.jpg) | References |

© 2026 VestGuard capstone team, Government Hydro Engineering College, Bandla, Bilaspur. All rights reserved.
