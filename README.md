# P Pranav

**Robotics Software Engineer** · robot learning · manipulation · ROS 2\
📍 Chennai, India · 🌐 [ppranav04.github.io](https://ppranav04.github.io/)

I build robot software end to end, from servo bus drivers and `ros2_control` to MoveIt, Nav2 and learned policies, and I measure whether it works.

- **Building:** a closed-form 5-DOF IK solver as a MoveIt 2 plugin for the SO-101 arm, benchmarked against KDL
- **Next:** imitation learning (ACT, Diffusion Policy) on SO-101 demonstrations
- **Interested in:** imitation learning, RL deployment, sim-to-real, manipulation

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/g1-sim2sim"><img src="https://raw.githubusercontent.com/ppranav04/g1-sim2sim/HEAD/docs/rollout/g1_menagerie_walk_turn.gif" alt="Unitree G1 walking in MuJoCo" width="100%"></a>

**[G1 Sim2Sim: RL Humanoid Policy Deployment](https://github.com/ppranav04/g1-sim2sim)**\
Takes a PPO walking policy for the Unitree G1 out of its training framework and runs it in plain **MuJoCo + ONNX Runtime** from two files: a policy and a spec.
- ONNX vs. original policy: max difference **1.3e-6**
- Inference: **p50 0.03 ms** on CPU (20 ms control step)
- Same tracking on the training and Menagerie models (within 0.003 m/s); stays up with 20 ms action delay and 1.0 m/s pushes

`MuJoCo · ONNX Runtime · PPO · Python`
</td>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/so101_manipulation_stack"><img src="https://raw.githubusercontent.com/ppranav04/so101_manipulation_stack/HEAD/docs/images/so101_rviz_view.png" alt="SO-101 arm in RViz" width="100%"></a>

**[SO-101 Manipulation Stack](https://github.com/ppranav04/so101_manipulation_stack)**\
A ROS 2 stack for the SO-101 arm, aimed at see-pick-place. The same controllers run on mock hardware, Gazebo and the real arm.
- C++ `ros2_control` driver for the STS3215 bus: **100 Hz**, p99 period 10.26 ms, 0 of 11,996 cycles over 15 ms
- MoveIt 2 plan and execute: **10/10** on mock, Gazebo and the real arm
- Next: closed-form IK vs. KDL, hand-eye calibration, RGB pick-and-place

`ROS 2 Jazzy · C++ · ros2_control · MoveIt 2 · Gazebo · CI`
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ppranav04/BT-101"><img src="https://raw.githubusercontent.com/ppranav04/BT-101/HEAD/docs/media/leader-follower/leader-follower.gif" alt="SO-101 leader-follower teleoperation" width="100%"></a>

**[BT-101: SO-101 Teleop → Imitation Learning](https://github.com/ppranav04/BT-101)**\
Joystick and leader-follower teleop, first checked with LeRobot and then rebuilt from scratch on the raw servo serial protocol.
- Loop rates of **145–500 Hz** on a 1 Mbps bus
- Profiled the loop: it is bus-bound, with about 99.5% of each cycle spent on serial round trips
- Next: record demonstrations and train **ACT** and **Diffusion Policy**

`Python · LeRobot · Feetech STS3215 · PyTorch`
</td>
<td width="50%" valign="top">
<a href="https://youtu.be/DCC3VNYN0Us"><img src="https://raw.githubusercontent.com/ppranav04/turtlebot3_factory_nav/HEAD/media/demo_thumbnail.jpg" alt="TurtleBot3 factory navigation demo" width="100%"></a>

**[TurtleBot3 Factory Navigation](https://github.com/ppranav04/turtlebot3_factory_nav)**\
A TurtleBot3 running Nav2 serves 4 CNC stations in a simulated factory. A first-come-first-served dispatcher sends it to each pickup while it avoids a moving pallet cart.
- Traced a **97° odometry heading loss** to wheel slip by comparing against Gazebo ground truth; after the fix, odometry stays **within 6 cm** over a full run
- Removed ghost obstacles in the costmap left by out-of-range lidar beams
- [Demo video](https://youtu.be/DCC3VNYN0Us)

`ROS 2 Jazzy · Nav2 · slam_toolbox · Gazebo Harmonic · Docker · CI`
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
