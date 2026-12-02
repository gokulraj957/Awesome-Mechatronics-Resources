# Awesome-Mechatronics-Resources
A curated list of mechatronics, robotics, and embedded systems resources
# Awesome Mechatronics Resources 🤖⚙️

A curated collection of tools, libraries, datasheets, frameworks, and learning resources for **Mechatronics, Robotics, and Embedded Systems** — compiled from hands-on project experience including air quality monitoring systems, hexapod surveillance robots, autonomous guided vehicles (AGVs), and national-level robotics competitions.

![Made with Love](https://img.shields.io/badge/Made%20with-%E2%9D%A4-red)
![Mechatronics](https://img.shields.io/badge/Field-Mechatronics-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen)

---

## 📑 Contents
- [Microcontrollers & Embedded Systems](#-microcontrollers--embedded-systems)
- [Sensors](#-sensors)
- [Motor Control & Drivers](#-motor-control--drivers)
- [CAD & Simulation Tools](#-cad--simulation-tools)
- [Robotics Frameworks](#-robotics-frameworks)
- [PCB Design](#-pcb-design)
- [Cloud, IoT & Data Logging](#-cloud-iot--data-logging)
- [3D Printing](#-3d-printing)
- [Competitions & Communities](#-competitions--communities)
- [Learning Resources](#-learning-resources)
- [Contributing](#-contributing)

---

## 🔌 Microcontrollers & Embedded Systems
- [Arduino ESP32 Core](https://github.com/espressif/arduino-esp32) — Official Arduino core for ESP32 / ESP32-CAM boards
- [ESP-IDF](https://github.com/espressif/esp-idf) — Espressif's native low-level development framework
- [PlatformIO](https://platformio.org/) — IDE/build system for multi-file, professional embedded projects
- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/) — Official docs for Pi-based edge computing projects
- [FreeRTOS](https://www.freertos.org/) — Real-time operating system for multitasking on microcontrollers

## 📡 Sensors
- **SGP40 (VOC / Air Quality)** — [Sensirion Gas Index Algorithm](https://github.com/Sensirion/arduino-gas-index-algorithm)
- **PMS5003 (Particulate Matter)** — [PMS Library](https://github.com/fu-hsi/pms)
- **DHT11 / DHT22 (Temp & Humidity)** — [Adafruit DHT Sensor Library](https://github.com/adafruit/DHT-sensor-library)
- **MQ Series Gas Sensors (MQ-7, MICS-2714, etc.)** — calibration notes, load resistor selection, and burn-in guidelines
- **IR Sensor Arrays** — for line-following and obstacle detection (multi-channel calibration tips)
- **GPS Modules (NEO-6M, etc.)** — [TinyGPS++ Library](https://github.com/mikalhart/TinyGPSPlus)

## ⚙️ Motor Control & Drivers
- **TB6612FNG Dual Motor Driver** — wiring diagrams, PWM control, and dead-time notes
- [Ingenium Drives](https://www.ingeniumdrives.com/) — BLDC motor kits for sumo, tug-of-war, and robo-soccer competitions
- Brushed vs. Brushless DC motor selection guides for competitive robotics
- [AccelStepper Library](https://github.com/waspinator/AccelStepper) — for stepper motor control

## 🛠️ CAD & Simulation Tools
- **SolidWorks** — parametric modeling for 3D-printable and machined mechanical parts
- **Autodesk Fusion 360** — integrated CAD/CAM for rapid prototyping
- **ANSYS** — basic FEA workflows for structural validation of robot chassis and mounts
- **MATLAB / Simulink** — control system modeling and simulation

## 🤖 Robotics Frameworks
- [ROS (Robot Operating System)](https://www.ros.org/) — beginner tutorials, node/topic structure, and package management
- [ROS Wiki Tutorials](http://wiki.ros.org/ROS/Tutorials) — official starting point for ROS beginners

## 🧩 PCB Design
- [KiCad](https://www.kicad.org/) — free, open-source schematic capture and PCB layout tool
- [KiCad Libraries](https://kicad.github.io/) — official component and footprint libraries

## ☁️ Cloud, IoT & Data Logging
- [Firebase Realtime Database](https://firebase.google.com/docs/database) — real-time sensor data sync for IoT dashboards
- [Blynk](https://blynk.io/) — quick IoT dashboard prototyping for ESP32/Arduino
- [ThingSpeak](https://thingspeak.com/) — open IoT platform for sensor data visualization

## 🖨️ 3D Printing
- [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) — open-source slicing software
- [Cura](https://github.com/Ultimaker/Cura) — widely used slicer with strong community support
- Material selection guides (PLA vs PETG vs ABS) for functional robotics parts

## 🏆 Competitions & Communities
- [Smart India Hackathon (SIH)](https://sih.gov.in/) — national-level hackathon for student innovators
- Rajasthan Green Innovation Challenge (RGCI) — sustainability-focused innovation competition
- Robotics events and workshops at IIT Madras, Anna University, and VIT Chennai
- [Robotics Stack Exchange](https://robotics.stackexchange.com/) — Q&A community for robotics developers

## 📚 Learning Resources
- [Embedded Systems (Coursera – University of Colorado)](https://www.coursera.org/specializations/iot)
- [Arduino Official Tutorials](https://docs.arduino.cc/tutorials/)
- [BotsTest](https://botstest.com/) — [Robotics learning roadmaps](https://botstest.com/roadmaps/) for tabletop arm projects, motion planning, and robot perception
- [Great Scott! (YouTube)](https://www.youtube.com/@greatscottlab) — electronics and embedded projects
- [GreatScott & Andreas Spiess (YouTube)](https://www.youtube.com/@AndreasSpiess) — IoT and ESP32-focused content
- [All About Circuits](https://www.allaboutcircuits.com/) — electronics theory and reference articles

---

## 🤝 Contributing
Contributions are welcome! If you know a great mechatronics/robotics resource that's missing:

1. Fork this repository
2. Add your resource under the relevant section (keep it alphabetical where possible)
3. Open a Pull Request with a short description

Please make sure links are working and resources are genuinely useful/high-quality before submitting.

---

## ⭐ Support
If you find this list useful, consider giving it a star — it helps others discover it too!

---

*Maintained by [Gokulraj] — Mechatronics Engineering student passionate about robotics, embedded systems, and automation.*
