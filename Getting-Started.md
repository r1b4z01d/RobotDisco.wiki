# Getting Started

You do not need the robot to build the workspace or run its tests.

## Clone

```
git clone --recurse-submodules https://github.com/r1b4z01d/RobotDisco.git ~/RobotDisco
```

## The rig (any machine with Docker)

The rig is a ROS 2 Jazzy container with the apt packages provisioning installs, minus Isaac ROS and CUDA.

```
rig/rig.sh image          # once, about 10 minutes
rig/rig.sh build          # colcon build of the whole workspace
rig/rig.sh test           # every package's tests, one package at a time
rig/rig.sh test rd_nav    # one package
rig/rig.sh sh             # a shell with the workspace sourced
```

What stands in for the hardware:

| Real thing | In the rig |
|---|---|
| RoboClaw base | ros2_control mock hardware |
| The world, lidars, odometry | `nav2_loopback_sim` |
| UR5e | `ur_robot_driver` with mock hardware; MoveIt with OMPL |
| AmazingHand | a UDP loopback that speaks the firmware's line protocol |
| AprilTag detector | a scripted detection publisher |
| Cameras | test patterns or image files on the camera topics |
| Whisper, Kokoro, the language model | fakes behind the same interfaces |
| The policy | a fake backend returning scripted actions |

## On a Jazzy machine

```
cd ~/RobotDisco
provision/apply_patches.sh                     # the patches for the vendored RoboClaw driver
colcon build --symlink-install
source install/setup.bash
ros2 launch rd_bringup robot.launch.py sim_mode:=true
```

Every package's launch takes `sim_mode:=true` to run on mock hardware.

## Running tests

Run the tests one package at a time (`colcon test --executor sequential`). The launch tests share one ROS domain
and the fakes' fixed ports, so two packages tested in parallel fail each other. While Isaac Sim is running, use
another `ROS_DOMAIN_ID` for tests, or the sim's clock and scans leak into them.

## What only real hardware can verify

USB enumeration, the RoboClaw link, lidar ranges, the audio sink, the gamepad's name and button numbers, the UR's
dashboard and remote-control mode, servo smoothness, Isaac ROS nodes and policy inference speed. Each package's
README ends with its own list.
