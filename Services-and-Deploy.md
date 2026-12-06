# Services and Deploy

## Supervisor units

On the robot every launch is a supervisor unit, defined in `src/rd_bringup/services/` and installed by
`provision.sh services`. Supervisor's own web page is on port 9999; the console's Services tab shows the same.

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

## Stopping a launch by hand

Signal the `ros2 launch` process only, with SIGINT. A signal to the whole process group kills the Nav2 nodes
before the launch knows it is shutting down, so it respawns them; a hard-killed launch leaves its nodes running.
From a script or an ssh command, start launches with `provision/tools/launch_bg.sh`: a plain `&` there inherits
SIGINT ignored, and a launch started that way never reacts to it.
