# Feras Tamer

**Mechatronics Engineer | Robotics & Autonomous Systems | AI Automation Specialist**

Mechatronics engineer interested in how robots perceive, plan and move. My projects cover ground
robots, a robot arm and a quadcopter: dynamics and adaptive control, state estimation, path planning and
tracking, kinematics, and the integration of computer vision with embedded hardware. Each one is tested, benchmarked and documented
with reproducible results.

📍 Lattakia, Syria · 📧 ferasaymantamer@gmail.com · [LinkedIn](https://linkedin.com/in/feras-tamer-918457400)

---

## About Me

- **B.Sc. in Mechatronics Engineering** (2024), Tishreen University, Lattakia.
- Interested in **mobile robotics and autonomous systems**, especially navigation and motion control.
- Experience with **robot dynamics and control**: Newton-Euler dynamics validated against PyBullet,
  computed-torque and Slotine-Li adaptive control with online payload estimation.
- Experience with **aerial robots in simulation**: quadcopter dynamics, minimum-snap trajectories and
  geometric control on SE(3), with in-flight estimation of an unknown payload.
- Experience with **motion planning and tracking**: A\* with curvature-checked smoothing, and Pure
  Pursuit, Stanley and Lyapunov-based tracking of a differential-drive robot; FK/IK, Jacobian and
  quintic trajectories for a 3-DOF arm.
- Experience with **state estimation and sensor fusion**: a self-calibrating EKF that fuses LiDAR and
  wheel odometry for a 3D-simulated robot, checked for statistical consistency (NEES).
- Experience **integrating computer vision with embedded systems**: my graduation project combined YOLOv8
  traffic-sign recognition with Arduino/ESP8266 control of a line-following robot.
- Currently working professionally in **AI automation** with Python-based systems.

## Research Interests

- Mobile Robotics
- Aerial Robotics
- Autonomous Navigation
- Robot Kinematics
- Motion Planning
- Trajectory Planning
- Control Systems
- State Estimation and Sensor Fusion
- Deep Reinforcement Learning for Robotics

---

## Featured Robotics Projects

### [Quadcopter Geometric Control](https://github.com/FerasTamer/quadcopter-geometric-control)

<a href="https://github.com/FerasTamer/quadcopter-geometric-control"><img src="https://raw.githubusercontent.com/FerasTamer/quadcopter-geometric-control/main/docs/flight.gif" width="480" alt="A simulated quadcopter flies through six gates in wind and picks up a payload halfway"></a>

A quadcopter simulation written from the equations up. The drone flies through six gates in wind, with a
payload whose mass it is not told.

- **Flight dynamics by hand** in NumPy, with the rigid-body motion checked against PyBullet, and a
  **minimum-snap trajectory** timed to 80 % of the motor limits.
- **Three controllers compared**: cascaded PID, geometric control on SE(3), and geometric control that
  also estimates mass and wind force in flight.
- **Precise is not the same as safe**: gains tuned for precision reach 1.3 cm error in calm air but fail
  after a large tilt. With calmer gains (13 cm), the estimating controller passes every gate in every
  test, up to 8 m/s wind or 0.4 kg of unknown payload, and recovers from almost upside down.
- Benchmark that regenerates every table and figure, PyBullet demo, 116 tests.

`Python` `NumPy` `SciPy` `PyBullet` `Matplotlib` `pytest`

### [Robot Arm Dynamics and Adaptive Control](https://github.com/FerasTamer/robot-arm-dynamics-control)

Rigid-body dynamics of a 3-DOF arm written from first principles, used inside four torque controllers
that run in closed loop against a PyBullet simulation of the same arm.

- **Recursive Newton-Euler dynamics**, mass matrix and Christoffel-consistent Coriolis matrix, validated
  against PyBullet's own inverse dynamics to 1e-8 N·m.
- **PD, PD + gravity, computed torque and Slotine-Li adaptive control**, compared at equal bandwidth.
- **Unknown payload**: after the arm grasps 1.7 kg, computed torque settles at 32 mm tracking error;
  the adaptive controller settles at 0.06 mm and estimates the mass as 1.698 kg.
- **Honest limit**: with ±20 % link-mass error the adaptive controller still tracks 10-16x better, but
  its payload estimate absorbs the error and stops being a mass measurement.
- Profiling-driven 10x speed-up, PyBullet GUI demo, 37 tests.

`Python` `NumPy` `PyBullet` `Matplotlib` `pytest`

### [3D Mobile Robot EKF Localization (PyBullet)](https://github.com/FerasTamer/mobile-robot-ekf-localization)

A differential-drive robot in a 3D physics simulation localises itself with a 360° LiDAR and wheel
encoders, then drives on its own estimate.

- **Extended Kalman Filter** with LiDAR landmark extraction, Mahalanobis gating and Joseph-form update.
- **Self-calibrating 5-state EKF** that learns the wheel-encoder scale errors online.
- **Consistency analysis (NEES/ANEES)**: the filter is checked against ground truth *and* against its
  own claimed uncertainty.
- **Scale-error sweep (0-6 %)**: during a LiDAR outage the classic EKF's error grows from 0.1 m to
  3.5 m and it becomes badly over-confident (ANEES up to 36 000); the self-calibrating EKF stays at
  0.09-0.15 m with ANEES ≈ 1.5.
- Interactive 3D demo, a benchmark that regenerates every figure, 41 tests.

`Python` `PyBullet` `NumPy` `Matplotlib` `pytest`

### [Autonomous Line-Following and Traffic-Aware Robot](https://github.com/FerasTamer/autonomous-line-following-traffic-aware-robot)

*Graduation project (team lead, 4 students), 2024; reviewed and revised in 2026.* A low-cost robot that
follows a line and reacts to traffic signs and obstacles.

- **YOLOv8** traffic-sign recognition on a camera stream; commands go over **UDP** to an **ESP8266**,
  which relays them to an **Arduino** that drives the motors.
- **2026 reproduction** of the detector training on the public dataset: test mAP50 0.956,
  mAP50-95 0.812 (clearly labelled as a reproduction, not the 2024 run).
- **Engineering review** of the as-built system (16 findings, safety issues marked) and a **revised
  firmware**: a priority state machine with fail-safe obstacle handling, link-loss stop, keep-alive and
  debounced detections, with a tested Python model of the controller.

`Python` `YOLOv8` `OpenCV` `Arduino` `ESP8266` `UDP` `pytest`

### [Mobile Robot Pathfinding Simulator & Path-Tracking Control](https://github.com/FerasTamer/mobile-robot-pathfinding-simulator)

A differential-drive robot that plans with A\* and tracks the smoothed path; three tracking controllers
are compared in a reproducible benchmark.

- **A\* planning** plus Chaikin smoothing, checked against the curvature the wheels can actually follow
  (3 iterations is the fewest that stays under the limit at cruise speed).
- **Pure Pursuit, Stanley and the Lyapunov-based Kanayama controller**, with the stability proof
  derived in the README and checked numerically.
- **Benchmark** over speed, initial offset, motor lag and localisation noise: 0.6 mm RMS error for the
  Lyapunov controller against 22 mm for Pure Pursuit at 0.4 m/s, plus where each one breaks down.
- Interactive Pygame GUI with live controller switching; 150 tests.

`Python` `Matplotlib` `Pygame` `pytest`

### [3-DOF RRR Robotic Arm: Kinematics and Trajectory Planning](https://github.com/FerasTamer/3DOF-RRR-Robotic-Arm-Simulation-with-Trajectory-Planning)

Kinematics of a yaw-pitch-pitch arm tracing a closed 3D "infinity" loop.

- **Analytic forward and inverse kinematics** with both elbow branches, workspace check and the
  **Jacobian** with its singularities.
- **Path + quintic time scaling**: the arm starts and stops at rest and the loop closes exactly.
- 2026 review of the original script: fixed an atan2 wrap that produced a false 93 rad/s velocity
  spike, and an unused quintic profile; the original is kept for comparison. 27 tests.

`Python` `NumPy` `Matplotlib` `pytest`

### [Mobile Robot Navigation Simulation](https://github.com/FerasTamer/Mobile-Robot-Navigation-Simulation)

Grid-based visualization comparing classic search algorithms for robot navigation.

- **A\***, **Dijkstra**, **BFS** and **DFS** on the same grid environment.
- Real-time visualization of the robot following the computed path.

`Python` `Pygame`

---

## Other Technical Projects

### [Differential-Drive Robot in ROS](https://github.com/FerasTamer/hybrid-robot-ros)

A ROS 1 (catkin) package: URDF/xacro model of a differential-drive robot, Gazebo and RViz launch files,
teleoperation, and a Lyapunov-based waypoint controller (polar coordinates) that reads `/odom` and
publishes `/cmd_vel`.

`ROS` `Gazebo` `RViz` `URDF` `Python`

### [Neural Network Training Expert Advisor](https://github.com/FerasTamer/neural-network-expert-advisor)

A **CLIPS-based expert system prototype** with a Tkinter GUI that gives rule-based recommendations
(overfitting, underfitting, learning rate, batch size) from training metrics entered by the user.

`Python` `CLIPS` `clipspy` `Tkinter`

---

## Technical Skills

| Area | Skills |
|---|---|
| **Programming** | Python, C/C++ (Arduino), MATLAB (university coursework) |
| **Robotics & Simulation** | Robot kinematics and dynamics (Newton-Euler), differential drive, quadcopters, trajectory planning (minimum snap), pathfinding, ROS 1, Gazebo, RViz, PyBullet, URDF |
| **Control** | Computed-torque and adaptive (Slotine-Li) control, geometric control on SE(3), path tracking (Pure Pursuit, Stanley), Lyapunov-based nonlinear control, controller benchmarking |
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
