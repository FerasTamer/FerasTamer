# Feras Tamer

**Mechatronics Engineer | Robotics & Autonomous Systems | AI Automation Specialist**

Mechatronics engineer interested in how mobile robots perceive, plan and move. My projects cover robot
kinematics, trajectory planning, path planning and the integration of computer vision with embedded
hardware, built and documented in Python.

📍 Lattakia, Syria · 📧 ferasaymantamer@gmail.com · [LinkedIn](https://linkedin.com/in/feras-tamer)

---

## About Me

- **B.Sc. in Mechatronics Engineering** (2024), Tishreen University, Lattakia.
- Interested in **mobile robotics and autonomous systems**, especially navigation and motion control.
- Experience with **robot simulation, trajectory planning and motion control**: a 3-DOF arm with
  analytical inverse kinematics and quintic trajectories, and a differential-drive robot that tracks A\*
  paths with Pure Pursuit, Stanley and a Lyapunov-based controller.
- Experience with **state estimation and sensor fusion**: a self-calibrating EKF that fuses LiDAR and
  wheel odometry for a 3D-simulated robot, checked for statistical consistency (NEES).
- Experience **integrating computer vision with embedded systems**: my graduation project combined YOLOv8
  traffic-sign recognition with Arduino/ESP8266 control of a line-following robot.
- Currently working professionally in **AI automation** with Python-based systems.

## Research Interests

- Mobile Robotics
- Autonomous Navigation
- Robot Kinematics
- Motion Planning
- Trajectory Planning
- Control Systems
- State Estimation and Sensor Fusion
- Deep Reinforcement Learning for Robotics

---

## Featured Robotics Projects

### [3D Mobile Robot EKF Localization (PyBullet)](https://github.com/FerasTamer/mobile-robot-ekf-localization)

A differential-drive robot in a 3D physics simulation localises itself with a 360° LiDAR and wheel
encoders, then drives on its own estimate with the Lyapunov-based tracking controller.

- **Extended Kalman Filter** with known landmarks: range-bearing updates, Mahalanobis gating and the
  Joseph-form covariance update. The landmark centres are extracted from the raw LiDAR beams.
- **Self-calibrating 5-state EKF** that learns the encoder scale errors online.
- **Consistency analysis (NEES)**: the filter is checked against ground truth *and* against its own
  claimed uncertainty.
- **Results** (5 seeds): dead reckoning drifts more than 4 m and hits the wall, while both EKFs
  localise to about 2 mm. During a 10 s LiDAR outage the classic EKF becomes over-confident, rejects
  the correct measurements and stays lost (about 3 m error). The self-calibrating EKF recovers
  (17.6 mm).
- Interactive 3D demo, a benchmark that regenerates every figure, and 41 tests.

`Python` `PyBullet` `NumPy` `Matplotlib` `pytest`

### [Mobile Robot Pathfinding Simulator & Path-Tracking Control](https://github.com/FerasTamer/mobile-robot-pathfinding-simulator)

A differential-drive robot that plans with A\* and then tracks the smoothed path. Three tracking
controllers are compared in a reproducible benchmark.

- **A\*** planning on an occupancy grid; the path is smoothed into an arc-length reference with
  curvature and signed cross-track error.
- **Three tracking controllers**: Pure Pursuit, Stanley (adapted to a unicycle), and the
  **Lyapunov-based Kanayama controller**, with its stability proof derived in the README and
  checked numerically.
- **Benchmark** over speed, initial offset, motor lag and localisation noise. On the A\* path at
  0.4 m/s, the Lyapunov controller tracks with 0.6 mm RMS error against 22 mm for Pure Pursuit. The
  benchmark also shows where each controller breaks down (wheel saturation, noise amplification).
- **Interactive Pygame GUI** with live controller switching; 146 tests, 98% core coverage.

`Python` `Matplotlib` `Pygame` `pytest`

### [Autonomous Line-Following and Traffic-Aware Robot](https://github.com/FerasTamer/autonomous-line-following-traffic-aware-robot)

*Graduation project.* A low-cost robot that follows a line and reacts to traffic signs.

- **YOLOv8** traffic-sign recognition (traffic lights, stop and speed-limit signs) on a camera stream.
- **Line following** with dual IR sensors and **obstacle detection** with an ultrasonic sensor.
- Recognized signs are sent over **UDP** to an **ESP8266**, which relays them to an **Arduino** that
  drives the motors and performs **traffic-aware speed adaptation** (stop, speed limits, traffic lights).
- The repository contains the vision and communication code and the full graduation project report.

`Python` `YOLOv8` `OpenCV` `Arduino` `ESP8266` `UDP`

### [3-DOF RRR Robotic Arm Simulation with Trajectory Planning](https://github.com/FerasTamer/3DOF-RRR-Robotic-Arm-Simulation-with-Trajectory-Planning)

Simulation of a three-degree-of-freedom revolute (RRR) manipulator.

- **Analytical inverse kinematics** for the RRR configuration.
- **Quintic polynomial** trajectory planning for smooth motion.
- **Position, velocity, acceleration and jerk** profiles.
- **3D visualization** and animation with multiple views.

`Python` `NumPy` `Matplotlib`

### [Mobile Robot Navigation Simulation](https://github.com/FerasTamer/Mobile-Robot-Navigation-Simulation)

Grid-based visualization comparing classic search algorithms for robot navigation.

- **A\***, **Dijkstra**, **BFS** and **DFS** on the same grid environment.
- Real-time visualization of the robot following the computed path.

`Python` `Pygame`

---

## Other Technical Projects

### [Neural Network Training Expert Advisor](https://github.com/FerasTamer/neural-network-expert-advisor)

A **CLIPS-based expert system prototype** with a Tkinter GUI that gives rule-based recommendations
(overfitting, underfitting, learning rate, batch size) from training metrics entered by the user.

`Python` `CLIPS` `clipspy` `Tkinter`

---

## Technical Skills

| Area | Skills |
|---|---|
| **Programming** | Python, C/C++, MATLAB |
| **Robotics & Simulation** | Robot kinematics, inverse kinematics, differential drive, trajectory planning, pathfinding, PyBullet, URDF |
| **Control** | Path tracking (Pure Pursuit, Stanley), Lyapunov-based nonlinear control, controller benchmarking |
| **State Estimation** | Extended Kalman Filter, sensor fusion (LiDAR + odometry), online calibration, NEES consistency testing |
| **AI & Computer Vision** | PyTorch, YOLOv8, computer vision, deep learning |
| **Embedded Systems** | Arduino, ESP8266, sensor integration |
| **Tools** | Git, GitHub, Pygame, Tkinter, CLIPS |

---

## Professional Experience

**AI Automation Specialist — Awamer Al-Shabaka**
Designing AI-driven automation and Python-based systems, and integrating them into business workflows.

---

## Education

**B.Sc. Mechatronics Engineering** — Tishreen University, Lattakia, 2024 · GPA 76.18%

## Languages

| Language | Level |
|---|---|
| Arabic | Native |
| English | B1 |
| Russian | Beginner |
