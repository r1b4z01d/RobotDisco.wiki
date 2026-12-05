# Base and Navigation

## The base (`rd_base`)

```
ros2 launch rd_base base.launch.py                                  # robot
ros2 launch rd_base base.launch.py sim_mode:=true joystick:=false   # mock hardware
```

A ros2_control diff-drive controller on the RoboClaw, a twist_mux for the three command sources, the Nav2
collision monitor, and the gamepad. Odometry is `/diff_cont/odom` and the `odom -> base_link` transform.

**Driving by gamepad:** hold RB (the deadman) and use the stick; LB is turbo. Nothing moves unless RB is held.
The pad goes through `joy_guard`, because the joystick driver keeps republishing a pad's last state after the
pad has gone away, which once drove the base forward on the first press of the deadman after a reboot.

**The RoboClaw link.** The board talks packet serial on the Jetson's header UART (see [[Hardware]]). The vendored
driver carries patches (`provision/patches/`): a baud-rate parameter, reading a reply until the line goes quiet,
two attempts per exchange and tolerance for half a second of failures. If the link stays down for 5 s,
`hardware_watchdog` ends the launch and supervisor starts a fresh one, because ros2_control never reactivates a
hardware component that reported an error. Probe tools are in `provision/tools/`
(`roboclaw_probe_uart.py`, `roboclaw_crc_soak.py`, `uart_loopback.py`).

Never open a `ttyTHS*` port below 9600 baud: the Tegra driver then fails every later open with
`Failed to enable FIFO mode: -110` until the UART clock is reset.

**The battery.** A small board on the pack (a D1 mini with an INA228, `firmware/RD_Battery_Monitor`) sends voltage,
current and temperature over UDP. `battery_monitor` publishes them as `/battery`, shows them in the console's
header, and has the robot say so when the pack is low and again, every five minutes, when it is nearly empty. The
pack's voltages are in `robot.yaml` under `battery`. Ask it: "Robot Disco, how is your battery".

### Odometry check

When the robot's idea of how far it drove or turned is off, localisation has to fight it on every move. The Backdoor
page (click the console's title) has an **Odometry check** card that measures the error and corrects it:

1. Stow the arm and give the robot 3 m of clear floor with walls in view.
2. **Drive straight** (2 m is the default). Mark the floor at a point on the robot before the run, tape from the mark
   to the same point afterwards, type the distance in and press **Use**. With no tape at hand, *Use the lidars' figure*
   takes the distance the lidars measured (good to a centimetre or two).
3. **Spin** two turns. The lidars lay the scan after the spin over the scan before it and report how far the robot
   really turned.
4. **Apply and restart the base** writes the three corrections (left and right wheel radius, wheel separation) and
   restarts the base so the wheels use them. Set the robot's pose again, then repeat both moves to confirm: the
   differences should be within about half a percent. A five turn spin gives a finer number once two turns are close.

The moves are driven by the wheels alone, below the gamepad and the browser pad in priority; the stop zone, the arm
guard, HALT and STOP on the card all end them. The numbers live in `/mnt/data/odom_calibration.yaml` on the robot and
every run is logged to `/mnt/data/outputs/odom_check.jsonl`. *Reset* puts all three back to 1.0.

## Navigation (`rd_nav`)

```
ros2 launch rd_nav nav.launch.py          # localisation (map server + AMCL) + Nav2
ros2 launch rd_nav slam.launch.py         # mapping instead of localisation
ros2 action send_goal /go_to_landmark rd_interfaces/action/GoToLandmark "{landmark: hallway}" --feedback
rd_keepout                                # rebuild the keep-out mask from keepout_zones.yaml
```

- **Controller:** MPPI as `FollowPath`; the older DWB tuning is kept as `FollowPathDWB` for comparison.
- **Costmaps:** the two filtered 2D scans everywhere, the Velodyne cloud in the local costmap only.
- **Maps:** a map is a pgm + yaml pair; keep-out zones are polygons in `keepout_zones.yaml` rendered to a mask.
  The active map is a pointer file. The console's Maps tab drives all of it.
  The repository ships a synthetic `demo` map; a robot keeps its own maps outside the repository in `$RD_MAPS_DIR`
  (`/mnt/data/maps`), next to its landmarks, routes and taught tag poses.
- **Landmarks:** named poses with optional tasks (a checkpoint, a task sentence, when it is done). The voice
  assistant and the route runner use the same store.

### Doors

The robot is 64 cm wide and about a metre long, and a house door is about 80 cm: it has to go through square and
centred. With the **door pass** on, a narrow opening on a route is taken on purpose rather than by luck:

1. Nav2 drives to about a metre before the door.
2. The robot finds the two door jambs in its lidar scans, which tell it where the middle of the opening really is and
   which way the wall runs.
3. It lines up on the door's axis and drives straight through at walking pace, holding the middle, then carries on
   to the goal.

If the door cannot be seen, something stands in it, or it is too narrow, the robot does not try: Nav2 takes over as
before. The gamepad, HALT and the stop zone work throughout.

Switch it and set its run-up, speed, widest opening and time limit in the Backdoor page's *Doorways* section: *Save* keeps them on the robot and they are in use at the next door (`robot.yaml` `base.door_pass` is the switch's value until something is saved).

### Getting a pose

Nav2 waits for an initial pose after a start. Three ways to give one:

1. the console's Live tab (click and drag on the map);
2. an **AprilTag**: `tag_corrector` relocates the robot whenever a taught tag is seen. Teach the tags once from a
   known pose with `ros2 service call /tag_corrector/teach_landmarks std_srvs/srv/Trigger`;
3. the Isaac ROS occupancy-grid localizer (optional, see [[Perception]]).

### Making a map

Start mapping from the Maps tab: it stops AMCL's unit and starts `rd_slam` (slam_toolbox). Drive the robot with
the gamepad, watch the map grow on the Live tab, save, then activate the new map.
