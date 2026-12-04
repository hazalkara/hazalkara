<h1 align="center">Hazal Kara</h1>
<p align="center">
  <b>Electrical & Electronics Engineer (M.Sc.) · Robotics · Embedded Systems · Computer Vision · UAV Control</b>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/hazal-kara-179650170/"><img src="https://img.shields.io/badge/LinkedIn-Hazal%20Kara-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

I build robots end to end: from the **PCB and firmware** on the microcontroller, through **kinematics, calibration and control**, to the **vision pipeline** that tells the robot where to go. My M.Sc. research reduced the positioning error of an industrial robot arm by **62.6%** with a hybrid ANN + Differential Evolution calibration method, and the flight controller I worked on earned two Rotary-Wing Originality awards at TEKNOFEST.

- 🤖 Robot arm **kinematics & calibration** (DH modelling, ANN, evolutionary optimisation, ROS 2)
- 👁️ **Computer vision** for robotics: stereo depth, detection, harvest cut-point localisation
- ✈️ **UAV flight control**: STM32 flight controller, PID tuning, 6-DOF modelling & simulation, INS
- 🔌 **Embedded hardware**: multi-layer PCB design (Altium, KiCad), STM32 / AVR / ESP32 firmware

---

### 🔭 Featured work

| Project | What it shows |
|---|---|
| [**greenhouse-harvest-tracking**](https://github.com/hazalkara/greenhouse-harvest-tracking) | AI-based harvest prediction for tomato greenhouses · ESP32 sensor modules over ESP-NOW, custom PCBs, Firebase, mobile app, regression models · harvest within **±3 days** · TÜBİTAK BiGG |
| [**robot-kinematic-calibration**](https://github.com/hazalkara/robot-kinematic-calibration) | M.Sc. thesis · Hybrid ANN + Differential Evolution calibration of a UR5 arm · 3D RMSE **2.87 → 1.07 mm** |
| [**dh-forward-kinematics-ann**](https://github.com/hazalkara/dh-forward-kinematics-ann) | Conference paper · ANN compensation of DH-parameter errors · **2.85 → 0.16 mm** (94.4%) |
| [**osta_harvesting_robot**](https://github.com/hazalkara/osta_harvesting_robot) | TÜBİTAK 1501 greenhouse harvesting robot · four 6-DOF arms, stereo vision, LiDAR · arm calibration, vision, control PCBs |
| [**flight_controller**](https://github.com/hazalkara/flight_controller) | STM32F407 flight-control board + firmware (SBUS, IMU, PID, Kalman altitude) · TEKNOFEST award |
| [**lotus-quadcopter-simulation**](https://github.com/hazalkara/lotus-quadcopter-simulation) | 6-DOF quadcopter model with cascaded PID control (altitude, attitude, x-y position) · Simulink → Python port, root-cause analysis of 5 model bugs, square-route flight within **±3 cm** |
| [**stereo-tomato-cut-point-detection**](https://github.com/hazalkara/stereo-tomato-cut-point-detection) | Stereo tomato & cut-point detection with a vision-language model + OpenCV / Pydantic validation |
| [**stereo_vision_distance**](https://github.com/hazalkara/stereo_vision_distance) | DIY stereo camera · calibration, rectification, SGBM + WLS disparity |
| [**strapdown-ins-mechanization**](https://github.com/hazalkara/strapdown-ins-mechanization) | Strapdown INS in the NED frame · attitude, velocity, position from 100 Hz IMU data |

<details>
<summary><b>More projects</b></summary>

- [hand_control_drone](https://github.com/hazalkara/hand_control_drone) — wearable gesture controller for a drone (MPU6050, nRF24L01, signal filtering)
- [image-retrieval-python](https://github.com/hazalkara/image-retrieval-python) — content-based image retrieval on CIFAR-10 (colour histograms vs. HOG, mAP)
- [signal-processing-fir-fourier](https://github.com/hazalkara/signal-processing-fir-fourier) — FIR filter design, 2D image filtering, DFT compression

</details>

---

### 📄 Publications

- **Kara, H.** (2026). *Kinematic Calibration of Industrial Robot Arms with Learning-Based (ANN + Differential Evolution) Parameter Optimization* [M.Sc. thesis, Ondokuz Mayıs University; in Turkish]. YÖK National Thesis Center, Thesis No. 1034222. · [Project page](https://github.com/hazalkara/robot-kinematic-calibration)
- **Kara, H.**, & Sancaktar, İ. (2025). *Reduction of Forward Kinematic Errors Arising from Nominal DH Parameters of a 6-Axis Robotic Arm Using Artificial Neural Networks.* 18th International İstanbul Scientific Research Congress, Proceedings Book Vol. 3. ISBN 978-9952-610-19-2. [doi:10.30546/19023.978-9952-610-19-2.2025.5114](https://doi.org/10.30546/19023.978-9952-610-19-2.2025.5114)

### 🏆 Awards & recognition

- **TEKNOFEST 2022** · TÜBİTAK 7th International UAV Competition — **Rotary-Wing Originality Award, 2nd place** (LOTUS UAV) · manual and autonomous flight with an in-house designed quadcopter
- **TEKNOFEST 2022** · Vertical Landing Rocket Competition — **3rd place** · circuit board design and control algorithms
- **TEKNOFEST 2021** · TÜBİTAK 6th International UAV Competition — **Rotary-Wing Originality Award, 2nd place** · own flight-control board design and firmware
- **2020** · TÜBİTAK 5th International UAV Competition — **Original Software Award** · in-house flight-control software integrated into a quadcopter
- **TEKNOFEST 2024** · Fighting UAV Competition — **Finalist**

### 💼 Experience

- **Co-Founder — Kalyos AI** · 2024 – · AI-powered tools for greenhouses · TÜBİTAK BiGG Seal of Excellence (2024) for an AI-based harvest scheduling system for tomato greenhouses
- **Technical Project Manager & R&D Engineer — Bytespark Robotics** · Sep 2022 – Sep 2026 · R&D on robotic arms for agricultural greenhouses: control & communication board design, real-time embedded software, image processing, kinematic modelling and identification of robot arms
- **Intern — TÜBİTAK UZAY** (Space Technologies Research Institute) · 2021 · CAN bus circuit design and development, PCB design and prototyping (Altium)
- **Intern — TÜBİTAK SAGE** (Defence Industries R&D Institute), Navigation Unit · 2021 · inertial navigation: position, velocity and attitude of a moving vehicle from IMU data (MATLAB & Simulink)
- **UAV & rocket competition teams** · 2020 – 2022 · flight-control board design, firmware, PID tuning and flight tests

### 🎓 Education

- **M.Sc., Electrical & Electronics Engineering** (thesis) — Ondokuz Mayıs University · 2026 · **GPA 3.63 / 4.00** · Thesis on robot kinematic calibration
- **B.Sc., Electrical & Electronics Engineering** — Ondokuz Mayıs University · 2022 · **GPA 3.26 / 4.00** · **2nd in department**

<sub>Both degrees come with an English-language <b>Diploma Supplement</b> following the European Commission / Council of Europe / UNESCO model for international recognition.</sub>

### 🤝 Volunteering

- **Coordinator — IEEE** · May 2019 – May 2020 · technical projects and interactive training to raise awareness of women in engineering; built an unmanned ground vehicle that detects people with image processing

---

### 🛠️ Tech stack

**Languages & tools**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" alt="C">
<img src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white" alt="C++">
<img src="https://img.shields.io/badge/MATLAB%20%2F%20Simulink-0076A8?logoColor=white" alt="MATLAB / Simulink">
<img src="https://img.shields.io/badge/ROS%202-22314E?logo=ros&logoColor=white" alt="ROS 2">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/NumPy%20%2F%20SciPy-013243?logo=numpy&logoColor=white" alt="NumPy / SciPy">
<img src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git">

**Embedded & hardware**
<br>
<img src="https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white" alt="STM32">
<img src="https://img.shields.io/badge/Arduino%20%2F%20AVR-00878F?logo=arduino&logoColor=white" alt="Arduino / AVR">
<img src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white" alt="ESP32">
<img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
<img src="https://img.shields.io/badge/Altium%20Designer-A5915F?logo=altiumdesigner&logoColor=white" alt="Altium Designer">
<img src="https://img.shields.io/badge/KiCad-314CB0?logo=kicad&logoColor=white" alt="KiCad">

**Methods**
<br>
Robot kinematics & DH calibration · PID control · 6-DOF dynamics · Kalman filtering · Inertial navigation · Stereo vision · Image processing · Neural networks · Evolutionary optimisation · Signal processing

---

<p align="center"><i>Open to roles in robotics, embedded systems, computer vision and autonomous systems.</i></p>
