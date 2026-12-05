# Provisioning

`provision/provision.sh` turns a freshly flashed Jetson AGX Orin into the robot PC: ROS 2 Jazzy and Isaac ROS 4.6
as host packages, this repository built at `~/RobotDisco`, every launch a supervisor unit. The full text, with what
each phase learned on the first run, is in
[`provision/README.md`](https://github.com/r1b4z01d/RobotDisco/blob/main/provision/README.md).

## Order of operations

1. **Back up first.** Flashing the NVMe destroys the data disk (maps, datasets, checkpoints, galleries).
2. **Flash JetPack 7.2.1** with NVIDIA's Jetson ISO from a USB stick: pick the stick in the UEFI boot manager,
   accept the QSPI update, choose *Install on NVMe*. On the storage screen the eMMC is listed first; choose the
   NVMe. Create user `rd`, computer name `robotdisco`.
3. **Install the JetPack components** (they are not in the image):
   `sudo apt update && sudo apt dist-upgrade`, reboot, `sudo apt install nvidia-jetpack`.
4. **Give the box internet** through a second uplink, then:
   ```
   git clone --recurse-submodules https://github.com/r1b4z01d/RobotDisco.git ~/RobotDisco
   ~/RobotDisco/provision/provision.sh all
   ```
5. Reboot, run `provision.sh network`, move the cable to the robot subnet.
6. Restore your own data: `SNAPSHOT=~/snapshot-YYYYMMDD provision.sh workspace audio`.

Do not run the "Prepare for shipping to end user" icon on the fresh desktop: it re-arms the first-boot wizard,
which crashes on this image and keeps the desktop and the GPU display driver from starting.

## Phases

Each phase can be run by name (`provision.sh udev`) and is safe to run again.

| Phase | Does |
|---|---|
| `preflight` | checks the user, sudo, Ubuntu 24.04 / aarch64 / JetPack, root on NVMe |
| `jetson` | Jetson packages, MAXN power mode at boot, `jetson_clocks`, jtop |
| `base` | apt packages, ssh, supervisor, chrony, hostname, `/etc/hosts`; disables the image's unused DHCP / DNS servers |
| `isaac` | NVIDIA's Isaac ROS 4.6 apt repository (the Jetson suite) and its OpenCV swap |
| `ros` | ROS 2 Jazzy, rosdep, the shell environment (Cyclone DDS, domain, `RD_ROBOT_CONFIG`) |
| `isaacpkgs` | the Isaac ROS packages |
| `groups`, `udev`, `sysctl` | device groups, udev rules, DDS receive buffers |
| `data` | the data disk layout |
| `workspace` | clone or update, submodules, patches, rosdep, `colcon build` |
| `venvs` | the Python environments: LeRobot (`/opt/vla`), face recognition, Whisper, Kokoro, the hand tracker |
| `audio` | the USB audio adapter as the default sink |
| `llm` | Ollama on loopback with a small local model |
| `display` | desktop autologin, no blanking, crash pop-ups off |
| `services` | the supervisor units, a saved clock for boots without network time |
| `network` | the static address on the robot subnet |

## Secrets

Nothing secret is in the repository. The voice assistant's keys (`ANTHROPIC_API_KEY`, the Home Assistant URL and
token) go into `~/.robot_face/voice.env` on the robot, mode 600; `provision/setup_voice.sh` writes an empty
template. Every unit sources that file.

## The GPU box

`provision/gpu/provision_gpu.sh` sets up an Ubuntu 24.04 workstation with an NVIDIA GPU: Jazzy, Isaac ROS, Isaac Sim
in a Python venv, the LeRobot environment. See
[`provision/gpu/README.md`](https://github.com/r1b4z01d/RobotDisco/blob/main/provision/gpu/README.md).
