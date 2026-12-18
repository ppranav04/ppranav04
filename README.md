# P Pranav

**Robotics Software Engineer** · robot learning · manipulation · ROS 2

I build robot software end to end, from servo bus drivers and `ros2_control` to MoveIt, Nav2 and learned policies, and I measure whether it works.

- **Building:** BT-101, a physical AI assistant inspired by DUM-E: a voice-responsive assistant arm that moves expressively while it talks
- **Interested in:** imitation learning, RL deployment, sim-to-real, manipulation

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/g1-sim2sim"><img src="assets/g1_walk.gif" alt="Unitree G1 walking in MuJoCo" width="100%"></a>

**[G1 Sim2Sim](https://github.com/ppranav04/g1-sim2sim)**\
`MuJoCo · ONNX Runtime · PPO · Python`

Deploys a PPO walking policy for the Unitree G1 in plain **MuJoCo + ONNX Runtime**, from just a policy file and a spec.
- ONNX vs. original policy: max difference **1.3e-6**
- Inference: **p50 0.03 ms** on CPU (20 ms control step)
- Same tracking on two G1 models (within 0.003 m/s); survives 20 ms delay and 1.0 m/s pushes
</td>
<td width="50%" valign="top">
<a href="https://youtu.be/DCC3VNYN0Us"><img src="https://raw.githubusercontent.com/ppranav04/turtlebot3_factory_nav/HEAD/media/demo_thumbnail.jpg" alt="TurtleBot3 factory navigation demo" width="100%"></a>

**[TurtleBot3 Factory Nav](https://github.com/ppranav04/turtlebot3_factory_nav)**\
`ROS 2 · Nav2 · slam_toolbox · Gazebo · Docker`

A Nav2 robot serves 4 CNC stations through a first-come-first-served dispatcher while it avoids a moving cart. [Demo video](https://youtu.be/DCC3VNYN0Us)
- Traced a **97° heading loss** to wheel slip; odometry now within **6 cm**
- Fixed costmap ghost obstacles left by out-of-range lidar beams
- Docker setup and GitHub Actions CI
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/so101-teleop"><img src="https://raw.githubusercontent.com/ppranav04/so101-teleop/HEAD/docs/media/leader-follower/leader-follower.gif" alt="SO-101 leader-follower teleoperation" width="100%"></a>

**[SO-101 Teleop](https://github.com/ppranav04/so101-teleop)**\
`Python · STS3215 · pygame · LeRobot`

From-scratch Xbox joystick and leader-follower teleop for the SO-101, built directly on the servo SDK and validated on hardware.
- Loop rates: **276–500 Hz** joystick, **145 Hz** leader-follower on a 1 Mbps bus
- Loop is bus-bound: ~99.5% of each cycle is serial round trips
- Side experiment: trained **ACT** on 15 demos with LeRobot; it learned the sequence but missed the grasp
</td>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/so101_manipulation_stack"><img src="assets/so101_rviz.png" alt="SO-101 arm in RViz" width="100%"></a>

**[SO-101 Manipulation Stack](https://github.com/ppranav04/so101_manipulation_stack)** · *on hiatus*\
`ROS 2 · C++ · ros2_control · MoveIt 2 · Gazebo`

A ROS 2 stack for see-pick-place. The same controllers run on mock hardware, Gazebo and the real arm.
- C++ STS3215 bus driver: **100 Hz**, p99 period 10.26 ms
- MoveIt 2 plan and execute: **10/10** on mock, Gazebo and the real arm
- Paused after M3. To do: closed-form IK, hand-eye calibration, pick-and-place
</td>
</tr>
</table>

### More Work

- **[Robotics Algorithms from Scratch](https://github.com/ppranav04/robotics-algorithms):** state estimation, SLAM, planning and control, each built in **Python and C++17/Eigen** and cross-checked on the same scenario data. EKF is done and UKF is in progress; Particle Filter, Graph SLAM, A\*, RRT\*, LQR and MPC are on the roadmap.
- **[Agrirover](https://github.com/ppranav04/agrirover):** tomato detection and 3D localization for a mobile manipulator. A custom YOLOv8n runs on a **Jetson Orin Nano** with a RealSense D435: ripe precision/recall 0.90/0.93, 3D localization RMSE **2.03 cm**, 28 FPS pipeline, driving a 5-DOF arm.

---

### Tech Stack

**Robotics**\
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![ros2_control](https://img.shields.io/badge/ros2__control-22314E?style=flat-square&logo=ros&logoColor=white)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-0A7E07?style=flat-square&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-FF6600?style=flat-square&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat-square&logoColor=white)

**Learning**\
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LeRobot](https://img.shields.io/badge/LeRobot-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=flat-square&logoColor=black)

**Engineering**\
![C++](https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Eigen](https://img.shields.io/badge/Eigen-3C6EB4?style=flat-square&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Jetson](https://img.shields.io/badge/Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)

**Foundations:** RL Policy Deployment (PPO, ONNX) · State Estimation (EKF, UKF) · Motion Planning (A\*, Visibility Graphs, MoveIt) · Kinematics & IK · Real-time Control Loops
