# Aasutosh Verma

**Robotics, Embedded Systems, Control Engineering and Hardware/PCB Design**

Fall 2027 MS applicant in Robotics and Mechatronics (Thesis track) · Nepal

[LinkedIn](https://linkedin.com/in/aasutoshvermaofficial) · [GitHub](https://github.com/Aasutosh-Verma-Official)

I build robots and the electronics that drive them. My open-source work is a set of ten simulation suites that implement planning, estimation and control algorithms from their equations, then test competing methods on the same seeded scenario in physics simulation. Alongside this, I design custom PCBs and ESP32-based wireless control hardware.

---

## Open-Source Robotics and Control Portfolio

Each repository includes a deterministic simulation, a pytest suite, benchmark plots and a 720p demo video, and is released under the MIT license. The projects are listed in the order they were built.

| # | Project | Domain | Core Math / Control Stack | Verified Benchmark Result |
| :-: | :--- | :--- | :--- | :--- |
| 1 | [quadrotor-6dof-3d-sim](https://github.com/Aasutosh-Verma-Official/quadrotor-6dof-3d-sim) | 6-DOF quadrotor 3D flight | 3D RRT\*, 7th-order Minimum-Snap trajectories, 9-state 3D EKF, Cascaded PID vs. 12-state LQR vs. Geometric SE(3) | Geometric SE(3) tracking RMSE **7.1 cm** vs. **20.1 cm** for Cascaded PID (64.9% lower); 3D EKF position RMSE **3.31 cm** vs. **13.96 m** for dead reckoning (99.76% lower); 0 collision steps |
| 2 | [robot-arm-6dof-sim](https://github.com/Aasutosh-Verma-Official/robot-arm-6dof-sim) | 6-DOF robotic arm kinematics and manipulation | Analytical FK and 6x6 Jacobian, Damped Least-Squares IK, SVD manipulability, RRT-Connect, minimum-jerk trajectories, Computed-Torque vs. Task-Space Impedance vs. Joint PID | CTC 3D end-effector RMSE **14.94 mm** vs. **73.91 mm** for Joint PID (79.78% lower) with an unmodeled 1.50 kg payload and a 22.0 N force pulse; 0 obstacle collisions |
| 3 | [hexapod-18dof-sim](https://github.com/Aasutosh-Verma-Official/hexapod-18dof-sim) | 18-DOF hexapod legged locomotion | Analytical 3-DOF leg FK/IK, tripod, ripple and wave gaits, support-polygon stability margins, IMU body stabilization | Tripod + IMU: **0.2645 m/s**, roll RMS **0.432°**, 0 falls over rough slats, a 6.0° ramp and an 11.5 N lateral push; IK round-trip error 1.13e-16 m |
| 4 | [lidar-slam-nav-sim](https://github.com/Aasutosh-Verma-Official/lidar-slam-nav-sim) | 2D LiDAR SLAM and mobile navigation | Scan-to-map LiDAR SLAM, Bayesian occupancy grid mapping, A\* vs. Dijkstra, Dynamic Window Approach | SLAM 2D ATE RMSE **3.64 cm** vs. **47.34 cm** for wheel odometry (92.31% lower); SLAM + A\* + DWA reached 9/9 waypoints with 0 collisions, while the odometry baseline reached 3/9 with 13 collisions |
| 5 | [autonomous-vehicle-mpc-sim](https://github.com/Aasutosh-Verma-Official/autonomous-vehicle-mpc-sim) | Autonomous vehicle estimation and optimal control | 5-state EKF fusing GPS, IMU and wheel odometry, receding-horizon QP MPC vs. Stanley vs. Pure Pursuit | MPC cross-track RMSE **36.09 cm** with 0 collisions, vs. 1 for Stanley and 3 for Pure Pursuit; EKF position RMSE **34.56 cm** vs. **658.37 cm** for dead-reckoned odometry (94.8% lower) |
| 6 | [multi-robot-warehouse-sim](https://github.com/Aasutosh-Verma-Official/multi-robot-warehouse-sim) | Multi-robot warehouse fleet coordination | Conflict-Based Search, prioritized Space-Time A\*, Hungarian task allocation, safety shield | 8 robots, 24 orders: CBS + Hungarian + Safety Shield completed **24/24** orders with **0** robot-robot collisions and **0** deadlocks; naive independent A\* completed 15/24 with 37 collisions and 9 deadlocks |
| 7 | [self-balancing-robot-sim](https://github.com/Aasutosh-Verma-Official/self-balancing-robot-sim) | Underactuated self-balancing robot | Euler-Lagrange dynamics, controllability and observability analysis, 2-state Kalman IMU fusion, Constrained QP MPC vs. Discrete LQR vs. Cascaded PID | QP MPC and LQR survived both pushes (0 falls) while Cascaded PID fell at 10.725 s on the -32 N push; QP MPC position RMSE **22.38 cm** and station-keeping hold **4.98 cm**; Kalman pitch RMSE **1.48°** |
| 8 | [visual-servoing-pick-place-sim](https://github.com/Aasutosh-Verma-Official/visual-servoing-pick-place-sim) | Eye-in-hand visual servoing pick-and-place | IBVS with 8x6 image Jacobian, PBVS with 3D Kabsch SVD pose estimation, Open-Loop IK baseline | Across 6 trials, IBVS succeeded **6/6** with **2.63 mm** mean XY grasp error; PBVS succeeded 5/6 and failed under camera calibration error (36.48 mm); Open-Loop IK succeeded 2/6 |
| 9 | [bldc-foc-tinyml-sim](https://github.com/Aasutosh-Verma-Official/bldc-foc-tinyml-sim) | Embedded BLDC motor control and edge fault diagnostics | FOC with SVPWM vs. 6-step commutation, Clarke/Park transforms, 20 kHz motor model, INT8 TinyML MLP exported as standalone C99 | FOC torque ripple **3.30%** vs. **41.94%** for 6-step (92.13% lower) and efficiency **88.59%** vs. **83.40%**; INT8 5-class fault classifier **98.89%** held-out accuracy (89/90) in **1.473 KB** flash, bit-exact with the Python INT8 model in compiled C99 |
| 10 | [quadruped-12dof-sim](https://github.com/Aasutosh-Verma-Official/quadruped-12dof-sim) | 12-DOF quadruped dynamic trot and push recovery | Analytical 3-DOF leg FK/IK, cycloid diagonal trot, IMU attitude stabilization, Raibert velocity-feedback foot placement | Raibert + Attitude survived the 15.0 s course with **0** falls, **8.157 m** traveled and **1.99°** roll RMSE, recovering from a -185 N lateral shove in **0.292 s**; the attitude-only and open-loop controllers both fell |

The benchmark figures above are taken from the `outputs` benchmark JSON files published in each repository.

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
| **Control and Estimation** | PID, LQR, Geometric SE(3) control, Computed-Torque and Impedance control, QP Model Predictive Control, Kalman and Extended Kalman filters, Raibert foot placement, IBVS and PBVS |
| **Robotics and Simulation** | PyBullet rigid-body physics, URDF robot models, forward and inverse kinematics, Jacobians, RRT\* and RRT-Connect planning, Minimum-Snap and minimum-jerk trajectories, A\*, Conflict-Based Search, DWA, 2D LiDAR SLAM |
| **Embedded and PCB Design** | KiCad schematic capture and PCB layout (up to 4 layers), ESP32, Arduino, Raspberry Pi 5, BLDC Field-Oriented Control, INT8 TinyML inference in C99 |
| **Languages and Tools** | Python, C (C99), NumPy, SciPy, Matplotlib, pytest, Git |
