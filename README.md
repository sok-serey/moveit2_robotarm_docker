<div align="center">

# MoveIt 2 Robot Arm — Pick & Place in Docker

**A 7-DOF robot arm that picks up an object and places it on another, simulated with ROS 2, MoveIt 2 and Gazebo, packaged in Docker so it runs on any computer.**

[![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros&logoColor=white)](https://docs.ros.org/en/jazzy/)
[![MoveIt 2](https://img.shields.io/badge/MoveIt%202-2.12-0A66C2)](https://moveit.picknik.ai/)
[![Gazebo Harmonic](https://img.shields.io/badge/Gazebo-Harmonic-F58113)](https://gazebosim.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-moveit__py-3776AB?logo=python&logoColor=white)](src/armstand_bringup/scripts/pick_place.py)
[![Docker build](https://github.com/sok-serey/moveit2_robotarm_docker/actions/workflows/docker-build.yml/badge.svg)](https://github.com/sok-serey/moveit2_robotarm_docker/actions/workflows/docker-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

<img src="docs/media/pick_place.gif" alt="Robot arm picking up a red cube and placing it on a blue block in Gazebo" width="480"/>

*The arm picks the red cube and places it on top of the blue block (Gazebo, real physics, sped up).*

</div>

---

## Features

- **Zero install**: ROS 2 Jazzy, MoveIt 2, Gazebo Harmonic and RViz in one Docker image. Works on Windows, macOS and Linux.
- **GUI in your browser**: RViz and Gazebo run in a virtual desktop at `http://localhost:6080`, with no X server or GPU setup.
- **Physics-based pick and place**: the gripper actually holds the cube by friction in Gazebo. Nothing is teleported.
- **Python task script** with `moveit_py`: collision-aware planning (OMPL), straight-line approach and lift (Pilz LIN), attaching and detaching objects in the planning scene.
- **Clean package split**: the robot's URDF and meshes are kept separate from the MoveIt, Gazebo and launch configuration.

## Table of contents

- [Quick start](#quick-start)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Customizing](#customizing)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Quick start

**Requirements:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows / macOS) or Docker Engine with the Compose plugin (Linux). Allow about 10 GB of disk space; 8 GB of RAM is recommended.

```bash
git clone https://github.com/sok-serey/moveit2_robotarm_docker.git
cd moveit2_robotarm_docker
docker compose up -d --build     # first build: 10–20 min
```

Open **http://localhost:6080** in your browser and click **Connect**. You now have a Linux desktop with everything installed.

> **Windows:** run the commands in PowerShell or a WSL terminal, with Docker Desktop running.
> **Apple Silicon:** if the build fails with a platform error, add `platform: linux/amd64` under the `robotarm` service in `docker-compose.yml`.

## Usage

Open a terminal in the browser desktop (*Applications → Terminal Emulator*), or from your own machine run `docker compose exec robotarm bash`.

### 1. Build the workspace

```bash
cd ~/ws && colcon build --symlink-install && source install/setup.bash
```

### 2. Run pick and place

**Terminal 1**: start Gazebo, MoveIt and RViz. Wait for `You can start planning now!` (about 1 minute):

```bash
ros2 launch armstand_bringup sim.launch.py
```

**Terminal 2**: run the task:

```bash
ros2 launch armstand_bringup pick_place.launch.py
```

```text
[pick_place] scene ready: table, red_cube, blue_block
[pick_place] gripper: open
[pick_place] moving: above the red cube
[pick_place] moving: down to the red cube
[pick_place] gripper: close (grasp)
[pick_place] moving: lift
[pick_place] moving: above the blue block
[pick_place] moving: down onto the blue block
[pick_place] gripper: open (release)
[pick_place] moving: home
[pick_place] pick and place finished!
```

Restart `sim.launch.py` to reset the scene.

| Option | Description |
|---|---|
| `sim.launch.py gui:=false` | Run Gazebo without its window (much faster on slow PCs) |
| `sim.launch.py rviz:=false` | Don't start RViz |

### 3. Other tools

<img src="docs/media/rviz_view.png" alt="The arm in RViz" width="220" align="right"/>

**Inspect the robot model**: RViz with a slider for each joint:

```bash
ros2 launch armstand_bringup display.launch.py
```

**Plan by hand**: with `sim.launch.py` running, in RViz open the *MotionPlanning* display, tick *Planning Request → Query Goal State*, drag the marker, then click **Plan & Execute**.

<br clear="right"/>

**MoveIt demo without Gazebo** (package made with the MoveIt Setup Assistant, mock hardware):

```bash
ros2 launch armstand_moveit_config demo.launch.py
```

Pick a goal state such as `ready` and click **Plan & Execute**. The joint angles are published on `/joint_states` (radians), which is the topic to forward to real motors.

Step-by-step guide with screenshots: [docs/moveit_setup_assistant_guide.pdf](docs/moveit_setup_assistant_guide.pdf).

To edit it again: `ros2 launch armstand_moveit_config setup_assistant.launch.py`. Regenerating overwrites three hand fixes in `config/`: float values and acceleration limits in `joint_limits.yaml`, and `action_ns` in `moveit_controllers.yaml`.

### Stop

```bash
docker compose down
```

## How it works

```mermaid
flowchart LR
    subgraph Docker["Docker container (ROS 2 Jazzy)"]
        direction LR
        S["pick_place.py<br/>(moveit_py)"] -- "plans with OMPL / Pilz" --> M["MoveIt 2"]
        S -- "trajectories" --> C["ros2_control<br/>arm_controller<br/>gripper_controller"]
        M -. "RViz display" .-> R["RViz"]
        C <--> G["Gazebo Harmonic<br/>(physics)"]
        G -- "/joint_states" --> S
    end
    B["Your browser<br/>localhost:6080"] --- V["noVNC desktop"] --- R
    V --- G
```

The pick and place sequence in [`pick_place.py`](src/armstand_bringup/scripts/pick_place.py):

1. Add the table, the cube and the block to MoveIt's planning scene, so motions avoid them.
2. Open the gripper and plan to a point 6 cm above the cube, with the gripper pointing down.
3. Move straight down (Pilz LIN), close the gripper and **attach** the cube to the gripper in the planning scene.
4. Lift, move above the blue block, and lower it straight down.
5. Open the gripper, **detach** the cube, move up and return home.

**Robot:** 7 revolute arm joints (`joint1`–`joint7`) plus a parallel gripper. `joint8` drives both fingers through URDF `<mimic>` joints: `0` = open (4 cm), `1` = closed.

## Project structure

```text
moveit2_robotarm_docker/
├── docker/
│   ├── Dockerfile              # ROS 2 Jazzy + MoveIt 2 + Gazebo + noVNC desktop
│   ├── entrypoint.sh
│   └── start-desktop.sh        # starts the browser desktop on port 6080
├── docker-compose.yml          # mounts ./src into the container workspace
├── docs/media/                 # GIF and screenshots for this README
└── src/
    ├── armstand_description/   # the robot: URDF + STL meshes only
    │   ├── urdf/armstand_moveit_config.urdf.xacro
    │   └── meshes/
    ├── armstand_bringup/       # everything that uses the robot
    │   ├── urdf/armstand.urdf.xacro    # robot + world link + TCP frame + ros2_control
    │   ├── config/
    │   │   ├── armstand.srdf           # planning groups (arm, gripper), named poses
    │   │   ├── kinematics.yaml         # KDL IK solver
    │   │   ├── joint_limits.yaml
    │   │   ├── ros2_controllers.yaml   # joint trajectory controllers
    │   │   ├── moveit_controllers.yaml
    │   │   ├── moveit_py.yaml          # planner settings for the Python script
    │   │   └── pilz_cartesian_limits.yaml
    │   ├── worlds/pick_place.sdf       # table, red cube, blue block
    │   ├── scripts/pick_place.py       # the pick and place task
    │   └── launch/
    │       ├── display.launch.py       # URDF viewer
    │       ├── sim.launch.py           # Gazebo + MoveIt + RViz
    │       └── pick_place.launch.py    # runs the task
    └── armstand_moveit_config/ # generated by MoveIt Setup Assistant (demo.launch.py, mock hardware)
```

`src/` is mounted into the container, so files you edit on your computer are used right away (rebuild with `colcon build` only after adding new files).

## Customizing

**Move the objects.** Change the positions in **both** [`worlds/pick_place.sdf`](src/armstand_bringup/worlds/pick_place.sdf) and the constants at the top of [`pick_place.py`](src/armstand_bringup/scripts/pick_place.py):

```python
CUBE   = {'pos': (-0.08, -0.27, 0.095), 'size': (0.03, 0.03, 0.03)}  # object to pick
TARGET = {'pos': ( 0.08, -0.27, 0.095), 'size': (0.05, 0.05, 0.03)}  # place on top of this
```

The arm hangs from the top of the stand, so with the gripper pointing down it reaches best between **z = 0.10 and 0.20 m**, in front of the stand (y from −0.18 to −0.34 m). The object must be narrower than the 4 cm gripper opening.

**Use your own robot.** Replace `src/armstand_description` with your URDF and meshes, then update the joint names in `armstand_bringup/urdf/armstand.urdf.xacro`, `config/*.yaml`, `config/armstand.srdf`, and the TCP offset.

## Troubleshooting

| Problem | Fix |
|---|---|
| `localhost:6080` doesn't load | Check the container is running with `docker compose ps`; look at `docker compose logs`. |
| `docker` not found in WSL | Start Docker Desktop and enable *Settings → Resources → WSL Integration*. |
| Build fails: *no space left* / *read-only file system* | Free disk space, or move Docker's disk image (*Settings → Resources → Advanced*). |
| Everything is very slow | Normal without a GPU. Use `sim.launch.py gui:=false`, and close RViz if you don't need it. |
| `arm_controller` failed to activate | Your PC is too slow for the timeouts: restart `sim.launch.py`, preferably with `gui:=false`. |
| Arm shows twice or in old colours in RViz | Old nodes are still running: `docker compose restart`, then launch again. |

## License

[MIT](LICENSE)

## Acknowledgements

Built with [ROS 2](https://www.ros.org/), [MoveIt 2](https://moveit.picknik.ai/), [Gazebo](https://gazebosim.org/), [ros2_control](https://control.ros.org/) and [noVNC](https://novnc.com/). The robot model was exported from SolidWorks with the [sw_urdf_exporter](http://wiki.ros.org/sw_urdf_exporter).
