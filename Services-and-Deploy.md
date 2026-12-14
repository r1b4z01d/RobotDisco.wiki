# Services and Deploy

## Supervisor units

On the robot every launch is a supervisor unit, defined in `src/rd_bringup/services/` and installed by
`provision.sh services`. Supervisor's own web page is on port 9999; the console's Services tab shows the same.

![The console's Services tab: every unit with its state, uptime and start, stop, restart and log buttons](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/console-services.jpg)

| Unit | Runs | At boot |
|---|---|---|
| `rd_base` | controller manager, twist_mux, collision monitor, gamepad | yes |
| `rd_perception` | lidars, RealSense, webcams, Isaac AprilTag | yes |
| `rd_nav` | map server, AMCL, Nav2, `GoToLandmark`, tag corrector | yes |
| `rd_slam` | slam_toolbox in place of AMCL | no: the Maps tab starts and stops it |
| `rd_arm` | UR driver, MoveIt, `ArmPower`, `Wave`, the hand, the streamer | yes |
| `rd_vla` | the policy runner | yes |
| `vla_infer_server` | SmolVLA on the Orin, loopback only | no: the runner starts it for a run and stops it after five idle minutes |
| `rd_audio`, `rd_face`, `rd_voice` | speech, the face, the voice assistant | yes |
| `rd_gps` | the GPS receiver's driver and its state, and the RTK corrections relay (an NTRIP client that feeds the receiver from the caster in `robot.yaml` `gps.rtk`; its login is the file `gps.rtk.login_file` on the robot only, and without it nothing connects); it keeps trying while the receiver is unplugged | yes |
| `rd_manager` | the web console on port 8092 | yes |
| `ollama` | the local fallback language model, loopback only | yes |

```
sudo supervisorctl status
sudo supervisorctl restart rd_nav
tail -f ~/RobotDisco/log/rd_nav.err.log
```

What a restart costs: `rd_base` resets odometry, `rd_nav` loses the pose (re-seed it from the console or an
AprilTag), `rd_face` greets and waves again, `rd_manager` freezes open pages for a few seconds.

## Deploying

The robot has no internet and is not git-synced; code gets there by rsync from a machine on the robot network.

```
provision/deploy_to_rd.sh                 # rsync, colcon build of what changed, restart the units that changed
provision/deploy_to_rd.sh --dry-run       # show what would change
provision/deploy_to_rd.sh --restart-all
```

It needs an ssh host named `RD`. Build directories, map working files and the robot's own landmark photos are
excluded.

## Settings kept from the console

The Backdoor page's **Settings** section changes node parameters and `robot.yaml` values without editing the
repository. What is changed there is kept beside the data, so a deploy does not touch it:

| File | Holds | How it reaches the programs |
|---|---|---|
| `<data>/settings/params.yaml` | node parameters, an ordinary ROS parameters file with one section a node | `rd_bringup` registers a launch extension (`launch_ros.node_action`, `rd_bringup/kept_params.py`): every node a `ros2 launch` starts is handed the file last on its command line, so a kept value stands over the package's own YAML and the launch file's own values |
| `<data>/settings/robot.yaml` | `robot.yaml` values, a flat list of `dotted.key: value` | `rd_bringup.config.load()` lays them over `config/robot.yaml`: only a key the file has, with a value of the same kind |

What to know:

- **Now and later.** A change is set on the running node at once and kept. A node that listens for changes (most of
  Nav2) uses it straight away; a node that read the value once when it started uses it after its service restarts.
  Nothing can tell from outside which kind a setting is, so the page names the service to restart. `robot.yaml`
  values are read at start only.
- **A refused value is not kept.** When the running node says no, the same value at its next start could stop it.
- **Not reached by the file:** components loaded into a container (the Isaac ROS nodes, cuMotion) take the kept
  values through their launch entries (`*kept('/apriltag')`); the console itself and the containers are set live only,
  and the page says so.
- **Never shown or changed there:** logins, tokens and keys, the weather's place, the GPS corrections settings, the
  addresses of the household's other services, the hand's tool voltage and the data folder.
- **Types.** A kept value keeps its parameter's type and text is always written in quotes. A file that holds anything
  but plain values (a hand edit gone wrong) is handed to no node, and the page says so in red.
- **Going back by hand:** delete the file (or a line of it) and restart the service. `RD_KEPT_PARAMS=""` or
  `RD_ROBOT_OVERLAY=""` in a unit's environment switches one off altogether.
- After a deploy that changes `rd_bringup/setup.py`, `rd_bringup` needs a `colcon build` on the robot: the extension
  is an entry point.

Routes: `GET /api/settings`, `GET /api/settings/node?node=/controller_server`, `GET /api/settings/changed`,
`POST /api/settings/set {node, name, value}`, `POST /api/settings/reset {node, name}`. The pseudo-node `robot.yaml`
is the file.

## Stopping a launch by hand

Signal the `ros2 launch` process only, with SIGINT. A signal to the whole process group kills the Nav2 nodes
before the launch knows it is shutting down, so it respawns them; a hard-killed launch leaves its nodes running.
From a script or an ssh command, start launches with `provision/tools/launch_bg.sh`: a plain `&` there inherits
SIGINT ignored, and a launch started that way never reacts to it.
