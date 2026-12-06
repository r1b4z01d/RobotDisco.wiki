# Architecture

## Repository layout

```
RobotDisco/
├── config/robot.yaml      every address, port and device path, once
├── src/                   the rd_* ROS 2 packages (below)
├── vendor/                ROS packages built from source where apt has no Jazzy binary (submodules)
├── firmware/AmazingHand/  the hand's CAD and ESP32 firmware (submodule)
├── provision/             JetPack 7.2 provisioning phases, package lists, udev, patches, tools
└── rig/                   the Docker test rig
```

## Packages

| Package | Role |
|---|---|
| `rd_interfaces` | the actions, service and messages every feature talks through |
| `rd_description` | the URDF / xacro, meshes, `robot_state_publisher` |
| `rd_bringup` | the `robot.yaml` loader, top-level launch, supervisor units |
| `rd_base` | ros2_control diff drive on the RoboClaw, twist_mux, collision monitor, gamepad |
| `rd_perception` | lidars, RealSense, webcams, Isaac ROS AprilTag and the optional Isaac layers |
| `rd_nav` | Nav2, maps and keep-out zones, SLAM, landmarks, `GoToLandmark`, the AprilTag pose corrector |
| `rd_arm` | UR driver, MoveIt (OMPL, optional cuMotion), the hand node, `Wave`, `ArmPower`, the streamer |
| `rd_vla` | inference server (SmolVLA), `RunPolicy`, the dataset recorder, teleop, checkpoint and eval registries |
| `rd_audio` | the `Say` action (Kokoro TTS), the speaker sink watchdog, volume |
| `rd_gps` | the GPS receiver through Septentrio's driver (`/gps/gpsfix`, `/gps/navsatfix`) and its state in words (`/gps/state`); RTK corrections from an NTRIP caster handed to the receiver (`ntrip.py`, not a ROS node) |
| `rd_face` | eyes and mouth, face recognition, the greeting, the LED panels |
| `rd_voice` | Whisper ears, the wake phrase, the brain and its skills, landmark tasks |
| `rd_manager` | the web console (FastAPI + rclpy in one process) |
| `rd_sim` | the Isaac Sim scene and ROS 2 bridge |

## Interfaces

Behaviours (voice, face, the route runner, the console) call capabilities only through these:

| Interface | Served by | Does |
|---|---|---|
| `action/GoToLandmark` | `rd_nav` | drive to a named place |
| `action/RunPolicy` | `rd_vla` | run a checkpoint on a task until done, timeout or cancel |
| `action/Wave` | `rd_arm` | play a recorded arm motion with planned moves in and out |
| `action/Say` | `rd_audio` | speak a text, feeding the mouth |
| `srv/ArmPower` | `rd_arm` | status, power on, power off, unlock, shutdown |
| `msg/TagDetectionArray` | `rd_perception` | AprilTag detections, independent of the detector |

Rules: an empty string in a goal means "the server's default"; every result carries a short `message` saying why
the goal ended; a server rejects a goal while another of its own is active instead of queueing it.

## How a request flows

"Robot Disco, pick up Tigger":

```
microphone -> rd_voice (Whisper, wake phrase, brain)
                 |-- Say ------------> rd_audio -> speaker, /mouth/audio -> rd_face (mouth moves)
                 |-- GoToLandmark ---> rd_nav -> Nav2 -> /cmd_vel_nav -> rd_base -> wheels
                 '-- RunPolicy ------> rd_vla runner -> inference server (SmolVLA)
                                           '-> /arm/target_pose, /hand/curls -> rd_arm -> UR5e + hand
```

## Velocity path

```
cmd_vel_joy (100) / cmd_vel_web (90) / cmd_vel_nav (10)
   -> twist_mux -> cmd_vel_raw -> collision_monitor -> /diff_cont/cmd_vel -> diff_cont -> wheels
```

The gamepad outranks the console, which outranks Nav2. The collision monitor slows or stops any of them from the
two filtered lidar scans. Every `cmd_vel` topic is `geometry_msgs/TwistStamped`.

## Configuration

```python
from rd_bringup import config
config.get("arm.ip")          # RD__arm__ip=... overrides it for one process
```
```
rd_config hand.ports.udp      # from the shell
```

Robot-specific data that must survive a redeploy lives outside the repository on the data disk (`/mnt/data`):
maps, landmarks and their photos, routes, taught tag poses, datasets, checkpoints, evals, the face gallery.
`src/rd_bringup/services/common.env` points the units at it.
