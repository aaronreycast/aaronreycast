<h1 align="center">Hi, I'm Aaron Reyes Castillo 👋</h1>
<h3 align="center">Robotics Software Engineer · Autonomous Systems</h3>
<p align="center">Localization &amp; State Estimation · ROS 2 / C++ · On-Robot Validation · Learning-Based Control</p>

---

I build **autonomy that runs on real hardware** - localization, state estimation and control - and I bring **hands-on production-validation rigor** from automotive manufacturing to the work.

🤖 **Research Assistant, Robust Field Autonomy Lab (Prof. Brendan Englot) @ Stevens** - building the localization layer for an autonomous surface vehicle in **ROS 2 Jazzy / C++ on an NVIDIA Jetson**. AprilTag-based pose estimation with PnP solving, multi-tag quaternion fusion and planar-ambiguity gating: **99.3% localization accuracy, 26 mm radial position error**, and **>0.5 m outliers cut from 20.3% to 1.2%** over a month of on-robot testing and log analysis. Next: a reinforcement-learning controller for station-keeping under varying wave conditions *(Fall 2026)*.

🚗 **Before grad school** - 3.5 years at AGP eGlass, **2+ of them in design validation and robotic-line work** across Tesla, Volvo and GM programs:
- **Tesla AP4 Autopilot glass** - GD&T validation of camera-bracket position and rotation on the first production runs, **Cpk 2.6–8.2** against a ±1.5 mm / 1° tolerance, reported under the Design Validation Process. NMI representative at the Tracy, CA plant *(Sep–Dec 2022)*.
- **Volvo V536N / P723N** - validated and brought a **five-arm ABB robotic line** into production in Monterrey, Mexico.
- **GM L246 (Cadillac Celestiq)** - calibrated the component-placement fixture and devised a **±2σ statistical grouping method** that identified the ~46% of each batch needing different settings; adopted by the project team.

🎓 **MEng in Robotics** @ Stevens Institute of Technology (**GPA 3.86**, expected Dec 2026) · Graduate Certificate in ML &amp; AI for Mechanical Engineering.
Coursework: Autonomous Navigation for Mobile Robots · Modern Control Engineering · Intro to Robotics · Machine Learning in Mech. Eng. · *(in progress)* Robot Manipulators · Computer Vision · Deep Learning.

🎯 **Open to full-time** Autonomous Systems / Robotics Software Engineer roles (perception, localization, planning, autonomy) - **Texas &amp; California**.

---

### 🛠️ Tech Stack

**Languages**
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat&logo=mathworks&logoColor=white)

**Autonomy & Robotics**
![ROS 2](https://img.shields.io/badge/ROS_2_Jazzy-22314E?style=flat&logo=ros&logoColor=white)
![Simulink](https://img.shields.io/badge/Simulink-FF7A00?style=flat&logo=mathworks&logoColor=white)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-2C3E91?style=flat)
![Gazebo](https://img.shields.io/badge/Gazebo_Harmonic-F58113?style=flat)
&nbsp;Manipulation · ros2_control · Localization &amp; State Estimation · AprilTag Pose Estimation · Multi-Tag Pose Fusion · Motion Planning · Finite-State Machines · PID &amp; Modern Control · Simscape Multibody

**Perception & ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
&nbsp;Deep Learning · Reinforcement Learning · Perception Pipelines

**Embedded & On-Robot**
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=flat&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
&nbsp;Real-robot deployment &amp; validation · Sensor calibration · Bag record/replay · Log &amp; telemetry analysis · Industrial robot cells (ABB, KUKA)

**Test, Validation & Metrology**
&nbsp;Design Validation (DVP) · Process Capability (Cp/Cpk) · GD&amp;T &amp; Dimensional Metrology · Root-Cause Analysis · Engineering Change Requests

---

### 📌 Featured Projects

**[AprilTag Localization for an Autonomous Surface Vehicle](https://github.com/aaronreycast/apriltag_localization)** &nbsp;·&nbsp; ROS 2 Jazzy · C++ · OpenCV &nbsp;·&nbsp; *research (RFAL @ Stevens)*
An absolute-localization layer for an ASV whose primary nav dead-reckons over time. PnP pose solving, transform-chain math, multi-tag quaternion averaging and planar-ambiguity gating on a monocular camera. **99.3% localization accuracy · 26 mm radial error with two tags · >0.5 m outliers reduced 20.3% → 1.2%.** Includes the verification procedure and accuracy characterization across the camera field of view.

**[AprilTag Detector - ROS 2 Camera Front-End](https://github.com/aaronreycast/apriltag_detector)** &nbsp;·&nbsp; ROS 2 · C++ · Python &nbsp;·&nbsp; *research (RFAL @ Stevens)*
Camera bring-up and detection front-end for the localization stack: gscam integration, per-resolution metric calibration, verification tooling, and bag record/replay so field runs can be reproduced and debugged off the vehicle.

**[Kinova Gen3 Pick-and-Place](https://github.com/aaronreycast/pick_and_place_kinova)** &nbsp;·&nbsp; ROS 2 Jazzy · C++ · MoveIt 2 · Gazebo Harmonic &nbsp;·&nbsp; *course project (ME 650 Robot Manipulators)*
A simulated 7-DoF Kinova Gen3 with a Robotiq 2F-85 gripper that picks a box off a table and places it upright on a target, holding it **by gripper-pad friction alone, with no simulated attachment**. A C++ `MoveGroupInterface` task node runs a 10-stage sequence using Pilz PTP and Cartesian paths over ros2_control, with a development log of **28 problems traced from symptom to cause to fix**. [Demo video](https://github.com/aaronreycast/pick_and_place_kinova#demo).

**[Multi-Robot Warehouse Simulation](https://github.com/aaronreycast/Multirobot-Warehouse-Simulation)** &nbsp;·&nbsp; MATLAB · Simulink · Simscape Multibody &nbsp;·&nbsp; *team project (ME 635, Group 11)*
A 4-robot warehouse fleet - dynamic task allocation, A\* planning, VFH avoidance and token-based corridor right-of-way - with a 2D decision engine driving a physics-based 3D Simscape visualization. **12/12 tasks completed, zero collisions across 77 priority-yield events, no deadlocks.**
**My role:** designed the dynamic **task allocator** and the **token-based FIFO corridor right-of-way** protocol, built the **entire 3D Simscape Multibody model** from scratch, and created the **2D→3D data pipeline** (pose/FSM logging, differential-drive wheel-angle derivation, frame transforms). *(A\* planning, VFH and analytics were teammates' contributions.)*

**[Autonomous Object Sorting Using a Mobile Robot](https://github.com/aaronreycast/Autonomous-Object-Sorting-using-a-Mobile-Robot)** &nbsp;·&nbsp; MATLAB / Simulink &nbsp;·&nbsp; *team project (ME 598)*
An autonomous mobile robot that navigates to objects and sorts them into predefined zones. **100% sorting accuracy across all six test configurations.**
**My role:** designed and implemented the **collision-avoidance control law** (distance-sensor-driven saturated-ramp velocity commands) keeping the robot clear of walls during navigation and plowing; **co-developed the path-planning roadmap** with teammates within a state-machine architecture.

---

### 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/al-reyes-castillo)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:aaronreycast@gmail.com)

---

<p align="center"><i>Autonomy on real hardware, backed by validation discipline.</i></p>
