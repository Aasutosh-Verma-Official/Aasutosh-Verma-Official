# Aasutosh Verma

**Robotics, Embedded Systems, Control Engineering and Hardware/PCB Design**

Fall 2027 MS applicant in Robotics and Mechatronics (Thesis track) · Nepal

[LinkedIn](https://linkedin.com/in/aasutoshvermaofficial) · [GitHub](https://github.com/Aasutosh-Verma-Official)

I build robots and the electronics that drive them. My open-source work is a set of fifteen repositories that implement planning, estimation, learning and control algorithms from their equations, then test competing methods on the same seeded scenario in physics simulation. Alongside this, I design custom PCBs and ESP32-based wireless control hardware.

---

## Open-Source Robotics and Control Portfolio

Each repository includes a deterministic simulation, verified benchmark outputs, plots and a 720p demo video, and is released under the MIT license. The projects are grouped by research track.

### Safe Autonomy and Formal Safety Control

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [cbf-safety-shield-robotics](https://github.com/Aasutosh-Verma-Official/cbf-safety-shield-robotics) | Safety shield for noisy AI robot planners | Time-varying Control Barrier Function QP with the obstacle-motion term ∂h/∂t, forward invariance of the safe set, bounded actuator limits, zero-dependency C99 filter | **0/100** collisions and **82.0%** safe goal completion with +0.003 m worst-case clearance across 100 scenarios at 50 Hz, vs. 97/100 collisions for the unshielded AI planner, 10/100 for a static-only CBF, and 33.0% safe goal completion for APF; C99 filter uses a 1,312 B static workspace at 0.20 µs mean per step and matches Python to 2.22e-16; 18/18 pytest tests pass |

### State Estimation, Sensor Fusion and ROS 2 Autonomy

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [esekf-gps-imu-fusion-sim](https://github.com/Aasutosh-Verma-Official/esekf-gps-imu-fusion-sim) | 15-state GPS/IMU/odometry sensor fusion | Quaternion Error-State EKF (Solà formulation), Joseph-form covariance, wheel odometry with non-holonomic constraints, magnetometer, χ² multipath gate, zero-dependency C99 port | 3D RMSE **0.40 m**; maximum drift in a 35 s tunnel **0.53 m** vs. **50.88 m** without odometry/NHC (96x tighter); 4/4 multipath spikes rejected (0 false positives); **100.0%** ±3σ consistency; C99 port uses 2,288 B static RAM at 3.64 µs/step and matches Python to 1.28e-12 m; 16/16 pytest tests pass |
| [ros2-esekf-mpc-autonomy](https://github.com/Aasutosh-Verma-Official/ros2-esekf-mpc-autonomy) | ROS 2 closed-loop ground vehicle autonomy | 3-node ROS 2 Jazzy stack in C++20 (rclcpp_lifecycle lifecycle nodes, URDF/TF2/RViz2, Dockerfile, GitHub Actions CI), 15-state ES-EKF localization, 50 Hz constrained Frenet MPC | Cross-track RMSE **0.28 m**; maximum cross-track error in a 35 s GPS tunnel outage **0.66 m** vs. **23.04 m** without odometry/NHC (35x tighter); maximum tunnel 3D drift **0.68 m** (70x tighter); 4/4 multipath spikes rejected; **99.54%** ±3σ consistency; ES-EKF 1.37 µs p50 / 1.67 µs p99, MPC 11.73 µs p50 / 18.84 µs p99, zero per-step heap allocations; 16/16 GoogleTest tests pass |
| [lidar-slam-nav-sim](https://github.com/Aasutosh-Verma-Official/lidar-slam-nav-sim) | 2D LiDAR SLAM and mobile navigation | Scan-to-map LiDAR SLAM, Bayesian occupancy grid mapping, A\* vs. Dijkstra, Dynamic Window Approach | SLAM 2D ATE RMSE **3.64 cm** vs. **47.34 cm** for wheel odometry (92.31% lower); SLAM + A\* + DWA reached 9/9 waypoints with 0 collisions, while the odometry baseline reached 3/9 with 13 collisions |
| [autonomous-vehicle-mpc-sim](https://github.com/Aasutosh-Verma-Official/autonomous-vehicle-mpc-sim) | Autonomous vehicle estimation and optimal control | 5-state EKF fusing GPS, IMU and wheel odometry, receding-horizon QP MPC vs. Stanley vs. Pure Pursuit | MPC cross-track RMSE **36.09 cm** with 0 collisions, vs. 1 for Stanley and 3 for Pure Pursuit; EKF position RMSE **34.56 cm** vs. **658.37 cm** for dead-reckoned odometry (94.8% lower) |

### Robot Learning and Manipulation

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [lerobot-act-manipulation-bench](https://github.com/Aasutosh-Verma-Official/lerobot-act-manipulation-bench) | 7-DOF Franka imitation learning in PyBullet | Action Chunking with Transformers (ACT), temporal ensembling, single-step behavior cloning, classical IK + PD, LeRobot v2.1 Parquet dataset (80 episodes, 9,600 frames, 30 Hz) | ACT + temporal ensembling (671,240 parameters, k = 16) reached **92.0%** overall success over 400 unseen rollouts, including **100%** under a 3-step (100 ms) actuation delay where classical IK + PD scored 0.0%, vs. **0.0%** for a parameter-matched single-step BC MLP; 1.605 ms/step on CPU; 16/16 pytest tests pass |
| [robot-arm-6dof-sim](https://github.com/Aasutosh-Verma-Official/robot-arm-6dof-sim) | 6-DOF robotic arm kinematics and manipulation | Analytical FK and 6x6 Jacobian, Damped Least-Squares IK, SVD manipulability, RRT-Connect, minimum-jerk trajectories, Computed-Torque vs. Task-Space Impedance vs. Joint PID | CTC 3D end-effector RMSE **14.94 mm** vs. **73.91 mm** for Joint PID (79.78% lower) with an unmodeled 1.50 kg payload and a 22.0 N force pulse; 0 obstacle collisions |
| [visual-servoing-pick-place-sim](https://github.com/Aasutosh-Verma-Official/visual-servoing-pick-place-sim) | Eye-in-hand visual servoing pick-and-place | IBVS with 8x6 image Jacobian, PBVS with 3D Kabsch SVD pose estimation, Open-Loop IK baseline | Across 6 trials, IBVS succeeded **6/6** with **2.63 mm** mean XY grasp error; PBVS succeeded 5/6 and failed under camera calibration error (36.48 mm); Open-Loop IK succeeded 2/6 |

### Dynamics and Feedback Control

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [rl-vs-lqr-control-sim](https://github.com/Aasutosh-Verma-Official/rl-vs-lqr-control-sim) | Deep RL vs. classical optimal control on a 3D cart-pole | From-scratch NumPy PPO, domain-randomized PPO with observation-action history, discrete LQR (DARE), constrained QP MPC (ADMM), 240 Hz PyBullet evaluation | Under 67 ms actuator latency plus sensor noise, only DR-PPO survived the full 10.0 s while LQR and QP MPC tipped over; on the combined reality-gap test DR-PPO reached **7.78°** pole RMSE vs. **11.49°** for LQR (32% lower), while QP MPC failed; discrete LQR passed 5/6 scenarios |
| [quadrotor-6dof-3d-sim](https://github.com/Aasutosh-Verma-Official/quadrotor-6dof-3d-sim) | 6-DOF quadrotor 3D flight | 3D RRT\*, 7th-order Minimum-Snap trajectories, 9-state 3D EKF, Cascaded PID vs. 12-state LQR vs. Geometric SE(3) | Geometric SE(3) tracking RMSE **7.1 cm** vs. **20.1 cm** for Cascaded PID (64.9% lower); 3D EKF position RMSE **3.31 cm** vs. **13.96 m** for dead reckoning (99.76% lower); 0 collision steps |
| [self-balancing-robot-sim](https://github.com/Aasutosh-Verma-Official/self-balancing-robot-sim) | Underactuated self-balancing robot | Euler-Lagrange dynamics, controllability and observability analysis, 2-state Kalman IMU fusion, Constrained QP MPC vs. Discrete LQR vs. Cascaded PID | QP MPC and LQR survived both pushes (0 falls) while Cascaded PID fell at 10.725 s on the -32 N push; QP MPC position RMSE **22.38 cm** and station-keeping hold **4.98 cm**; Kalman pitch RMSE **1.48°** |

### Legged Locomotion

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [hexapod-18dof-sim](https://github.com/Aasutosh-Verma-Official/hexapod-18dof-sim) | 18-DOF hexapod legged locomotion | Analytical 3-DOF leg FK/IK, tripod, ripple and wave gaits, support-polygon stability margins, IMU body stabilization | Tripod + IMU: **0.2645 m/s**, roll RMS **0.432°**, 0 falls over rough slats, a 6.0° ramp and an 11.5 N lateral push; IK round-trip error 1.13e-16 m |
| [quadruped-12dof-sim](https://github.com/Aasutosh-Verma-Official/quadruped-12dof-sim) | 12-DOF quadruped dynamic trot and push recovery | Analytical 3-DOF leg FK/IK, cycloid diagonal trot, IMU attitude stabilization, Raibert velocity-feedback foot placement | Raibert + Attitude survived the 15.0 s course with **0** falls, **8.157 m** traveled and **1.99°** roll RMSE, recovering from a -185 N lateral shove in **0.292 s**; the attitude-only and open-loop controllers both fell |

### Multi-Robot Coordination

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [multi-robot-warehouse-sim](https://github.com/Aasutosh-Verma-Official/multi-robot-warehouse-sim) | Multi-robot warehouse fleet coordination | Conflict-Based Search, prioritized Space-Time A\*, Hungarian task allocation, safety shield | 8 robots, 24 orders: CBS + Hungarian + Safety Shield completed **24/24** orders with **0** robot-robot collisions and **0** deadlocks; naive independent A\* completed 15/24 with 37 collisions and 9 deadlocks |

### Embedded Motor Control and Edge AI

| Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :--- | :--- | :--- | :--- |
| [bldc-foc-tinyml-sim](https://github.com/Aasutosh-Verma-Official/bldc-foc-tinyml-sim) | Embedded BLDC motor control and edge fault diagnostics | FOC with SVPWM vs. 6-step commutation, Clarke/Park transforms, 20 kHz motor model, INT8 TinyML MLP exported as standalone C99 | FOC torque ripple **3.30%** vs. **41.94%** for 6-step (92.13% lower) and efficiency **88.59%** vs. **83.40%**; INT8 5-class fault classifier **98.89%** held-out accuracy (89/90) in **1.473 KB** flash, bit-exact with the Python INT8 model in compiled C99 |

The benchmark figures above are taken from the benchmark outputs and README tables published in each repository.

---

## Featured Open-Source Hardware

### Anviar Biowear Node v0.1
A wearable sensor node for a shin or ankle strap, based on the Seeed XIAO ESP32-S3, designed to stream IMU, pressure-insole, EMG and temperature data wirelessly and sync multiple nodes over ESP-NOW.

- [anviar-biowear-node](https://github.com/Aasutosh-Verma-Official/anviar-biowear-node): KiCad 10 PCB design released as open-source hardware (Apache-2.0), with both the SMD and THT versions in one repository. Design complete; not yet fabricated. Made by Aasutosh Verma, Anviar Technologies.

---

## Hardware, PCB and Embedded Systems

- **Custom PCB design in KiCad:** four custom boards, up to 4-layer motor and wireless control boards, including a four-layer water-pump controller and the P014 Wireless Dual Water-Tank Controller.
- **ESP32 carrier boards and wireless automation:** plug-and-play carrier boards that fit ready-made ESP32 modules and sensors, used for wireless sensing and control products.
- **Autonomous ride-on vehicle prototype:** Raspberry Pi 5 with a 26-TOPS AI accelerator and an IMX500 AI vision sensor.
- **Real-time hand tracking:** MediaPipe-based hand-tracking systems running from a standard camera.
- **Anviar Technologies Pvt. Ltd.:** engineering lead on communication and embedded hardware systems in Nepal.

---

## Core Technical Stack

| Area | Tools and Methods |
| :--- | :--- |
| **Control and Estimation** | PID, LQR, Geometric SE(3) control, time-varying CBF-QP safety filters, 15-state Error-State EKF, Computed-Torque and Impedance control, QP Model Predictive Control, Kalman and Extended Kalman filters, Raibert foot placement, IBVS and PBVS |
| **Robotics and Simulation** | PyBullet rigid-body physics, ROS 2 Jazzy (rclcpp, TF2, RViz2), ACT imitation learning, PPO reinforcement learning, URDF robot models, forward and inverse kinematics, Jacobians, RRT\* and RRT-Connect planning, Minimum-Snap and minimum-jerk trajectories, A\*, Conflict-Based Search, DWA, 2D LiDAR SLAM |
| **Embedded and PCB Design** | KiCad schematic capture and PCB layout (up to 4 layers), ESP32, Arduino, Raspberry Pi 5, BLDC Field-Oriented Control, INT8 TinyML inference in C99 |
| **Languages and Tools** | Python, C (C99), C++ (C++20), ROS 2, NumPy, SciPy, Matplotlib, pytest, Git |
