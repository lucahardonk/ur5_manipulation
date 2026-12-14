# UR5 Manipulation

Pick and place with a UR5 robotic arm in simulation: 3D object pose detection, joint-space and task-space trajectories with SLERP orientation interpolation, plus a soft pneumatic gripper I recreated in silicone.

![Type: Course project](https://img.shields.io/badge/Type-Course%20project-blue)
![Status: Working in simulation](https://img.shields.io/badge/Status-Working%20in%20simulation-orange)
![Category: Robotics](https://img.shields.io/badge/Category-Robotics-red)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?logo=ros&logoColor=white)
![UR5](https://img.shields.io/badge/UR5-lightgrey)
![Pneumatics](https://img.shields.io/badge/Pneumatics-lightgrey)

![UR5 Manipulation poster: the UR5 in RViz with trajectory frames, 3D pose detection and the soft pneumatic gripper](project_poster.png)

▶️ [Watch the main video on YouTube](https://youtu.be/AHXESDaahys)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [File guide](#files)
- [Project photos](#photos)
- [Videos](#videos)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

This project was built for the undergraduate course **Introduction to Robotics** at the **University of Trento**.

The goal was a **pick and place** task with a **UR5** robotic arm. Along the way, we experimented with many different technologies:
- **3D pose detection** of objects with an Intel 3D camera, for object manipulation;
- **joint-space and task-space trajectories**;
- **singularity avoidance**;
- **trajectory planning with SLERP interpolation**.

Overall, the project **succeeded in simulation**; it still has to be tested on the real arm.

The original submitted repository is no longer available online. This repository shares the real-life footage of the work.

In addition, I **recreated the soft robotic gripper** by casting silicone fingers in a 3D-printed mold, and I actuated it pneumatically with success.

<a id="operation"></a>
## ⚙️ How It Works

1. **Perception:** a 3D camera looks at the objects, and the pose detection estimates their **position and orientation** (a 3D bounding box with a coordinate frame for each object).
2. **Planning:** the arm moves from pose to pose through planned trajectories, in **joint space** or in **task space**, while avoiding singularities. In a singularity, the arm loses the ability to move in some direction.
3. **Orientation with SLERP:** the tool orientation between two poses is interpolated with **SLERP** (spherical linear interpolation of quaternions). This way, the gripper rotates smoothly and evenly instead of taking an odd path. In RViz you can see this as a row of intermediate frames along the trajectory.
4. **Pick and place:** the arm reaches the object, grasps it and places it at the target, all in simulation.

**The soft gripper:** its fingers are hollow silicone parts with ridges. When air is pushed in, the ridges expand unevenly and the fingers bend closed around the object. When the air is released, they open again. In my prototype, a **manual air piston** supplies the air.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| UR5 robotic arm | The manipulator for pick and place | Worked on its motion in simulation |
| ROS 2 + RViz | Robot software and visualisation | Ran the simulation and visualised frames and trajectories |
| Intel 3D camera | 3D object pose detection | Experimented with pose estimation for manipulation |
| Joint- and task-space trajectories | Moving the arm between poses | Experimented with both, plus singularity avoidance |
| SLERP interpolation | Smooth tool orientation between poses | Used it for trajectory planning |
| Silicone + 3D-printed mold | Soft gripper fingers | Designed the mold and cast the fingers |
| Pneumatics (manual air piston) | Gripper actuation | Built the actuation and tested the grasp |

### 🔍 Engineering Spotlight: SLERP for tool orientation

**Why I used it:** position is easy to interpolate in a straight line, but orientation is not. Interpolating rotation angles one by one can make the tool spin in unexpected ways.

**Implementation:** the start and end orientations are written as quaternions, and SLERP moves between them along the shortest arc at a constant rate. The [SLERP video](https://youtu.be/5d4sLjeiZd0) and the RViz photo below show the intermediate frames of the tool along the path.

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`project_poster.png`](project_poster.png) | The project poster |
| [`media/`](media) | Photos of the simulation, the pose detection and the soft gripper |

The original code was in the submitted course repository, which is no longer available online.

<a id="photos"></a>
## 🖼️ Project Photos

![UR5 in RViz above the table with its frames](media/rviz_ur5_frames_table.jpg)

*The UR5 in RViz above the work table, with the `base_link` and `flange` frames.*

![SLERP trajectory in RViz](media/rviz_slerp_trajectory.jpg)

*A trajectory with SLERP: each red/green pair is an intermediate tool frame along the path.*

![Pick and place frames in RViz](media/rviz_pick_and_place_frames.jpg)

*Pick and place targets on the table, shown as coordinate frames.*

![Simulation running on the PC](media/rviz_simulation_setup.jpg)

*The simulation running on the PC, with RViz and the terminals.*

![3D pose detection with bounding boxes](media/3d_pose_detection.jpg)

*3D pose detection: each object gets a 3D bounding box and a coordinate frame.*

![Soft gripper open](media/soft_gripper_open.jpg)

*The recreated soft gripper, open.*

![Soft gripper closed](media/soft_gripper_closed.jpg)

*The gripper with the fingers bent by the air pressure.*

![Silicone fingers](media/silicone_fingers.jpg)

*The silicone fingers cast in the 3D-printed mold.*

![Soft gripper with the manual air piston](media/soft_gripper_with_piston.jpg)

*The whole prototype: the fingers, the tubes and the manual air piston.*

<a id="videos"></a>
## 🎬 Videos

- ▶️ [Main video](https://youtu.be/AHXESDaahys)
- ▶️ [SLERP trajectory](https://youtu.be/5d4sLjeiZd0)
- ▶️ [Pick and place](https://youtu.be/Xyv_HV6b0RQ)

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** — Part of the team for the UR5 pick and place, and recreated the soft pneumatic gripper.
- **Keith Leoni** and **Niccolò Lechthaler** — Teammates. Thanks for the teamwork and for putting this project together.

<a id="future"></a>
## 🔭 Future Work

- **What I'd add:** testing the whole pick and place on the **real UR5 arm**, since so far it works only in simulation.
- **What I'd do differently:** keep the code in a repository I own. The submitted repository is no longer online, so only the footage remains.
