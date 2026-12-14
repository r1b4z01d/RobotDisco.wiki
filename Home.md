# Robot Disco

![Robot Disco in the living room: the face on its front screen, the LED panels on its sides, the arm behind](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/robot-disco.jpg)

Robot Disco is a home-built mobile manipulator: a differential-drive base carrying a UR5e arm with an 8-DOF
[AmazingHand](https://github.com/r1b4z01d/AmazingHand), an animated face, a microphone and a speaker. It maps and
navigates a home, recognises the people it meets and greets them, answers by voice, and runs learned
vision-language-action policies (SmolVLA) to pick things up.

This repository is version 5.0 of its software: one colcon workspace of `rd_*` ROS 2 packages on
**ROS 2 Jazzy + Isaac ROS 4.6**, for a **Jetson AGX Orin on JetPack 7.2.1 / Ubuntu 24.04**. A GPU workstation
trains the policies, runs Isaac Sim and mirrors the web console. It replaces
[rd_ws](https://github.com/r1b4z01d/rd_ws) (v1: Humble on JetPack 6).

**Status (2026-11-11):** the robot is flashed and provisioned, eleven supervisor units start at boot, and every
subsystem has run on the hardware: driving, mapping and Nav2 goals, AprilTag localisation, the arm and hand, face
recognition and greeting, voice, the web console. A full policy run on the real arm is the main open item.

## Where to start

| I want to... | Page |
|---|---|
| understand how the pieces fit | [[Architecture]] |
| know what the robot is made of | [[Hardware]] |
| build and test without a robot | [[Getting Started]] |
| set up a Jetson from scratch | [[Provisioning]] |
| start, stop and update the robot's software | [[Services and Deploy]] |
| drive it from a browser | [[Web Console]] |
| record demonstrations and train a policy | [[Teleop and Recording]], [[Policies (VLA)|Policies]] |
| work on one subsystem | [[Base and Navigation]], [[Perception]], [[Arm and Hand]], [[Policies (VLA)|Policies]], [[Face, Voice and Audio|Face Voice and Audio]] |
| run it in Isaac Sim | [[Simulation]] |
| fix something that broke | [[Troubleshooting]] |

## Principles of the 5.0 rebuild

- **One address book.** Every IP, port and device path lives in `config/robot.yaml`; a test fails if any other
  source file types an IP address.
- **Features call capabilities through interfaces.** Voice, face, routes and the console reach navigation, the arm,
  the policy and speech only through the `rd_interfaces` actions. Nothing spawns a script.
- **One console.** `rd_manager` serves every page on one port.
- **Everything is tested before it reaches the robot.** Each package has unit tests and a launch test that run in a
  Docker rig with mock hardware.
- **One unit per launch.** On the robot each launch file is a supervisor unit.

## License

The code is [CC BY-NC-SA 4.0](https://github.com/r1b4z01d/RobotDisco/blob/main/LICENSE). Submodules under `vendor/`
and `firmware/` keep their own licenses.
