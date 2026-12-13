# Troubleshooting

Problems that actually happened, and what they were.

## First: do not trust "done"

A node reporting success says the software ran. It does not say pixels lit or sound came out. Before calling a
physical output working, check it independently: grab the screen, record the speaker with the robot's own
microphone, compare odometry with a lidar, or go and look.

## Base

| Symptom | Cause and fix |
|---|---|
| Base will not move, the console's Driving row says "Held still: no scans from the back lidar" | The collision monitor stops the base when a lidar it waits for is silent. The S2E drops off the network now and then: check its power and Ethernet plugs. Its driver leaves after 10 s without a scan (`silent_restart_s` in robot.yaml) and is started again, so the scans return by themselves once the lidar answers; restart `rd_perception` if they have not after half a minute. |
| Unit RUNNING but the robot will not drive and there is no odometry | One late RoboClaw reply deactivated the wheel hardware. Fixed by the retry patch and `hardware_watchdog`; if it recurs, `sudo supervisorctl restart rd_base`. |
| Robot creeps forward on the first press of the deadman after a reboot | Stale pad state republished by the joystick driver. `joy_guard` holds each control at rest until it has really moved. |
| Deadman does nothing | The button numbers differ between Bluetooth and the 2.4 GHz receiver; `gamepad:` in `robot.yaml` must match the link in use. |
| `Failed to enable FIFO mode: -110` on `ttyTHS1` | Something opened the port below 9600 baud. Reset the UART clock (see `provision/README.md`). |

## Navigation

| Symptom | Cause and fix |
|---|---|
| Nav2 never becomes active after boot | It is waiting for an initial pose. Give one from the Live tab or show it a taught AprilTag. |
| Nav2 bringup aborts shortly after a cold boot | The clock jumped when network time arrived, and the costmaps timed out waiting for a transform. The costmaps now wait longer and a saved clock is restored at boot. |
| Obstacles drawn too close or too far in front | The S1's range fault; check the `scan_range_offset` log for the correction it is applying. |
| The robot refuses a doorway it fits through | Inflation. The local costmap's `cost_scaling_factor` controls how fast cost falls off from obstacles. |
| No `scan_filtered` | The scan filters need TF; `rd_base` (robot_state_publisher) must be running. |
| AprilTags not detected | Light. Also check the Isaac AprilTag container is up in `rd_perception`. |
| Mapping started but the map does not appear | slam_toolbox is a lifecycle node and needs its lifecycle manager; check the `rd_slam` log. |

## Arm

| Symptom | Cause and fix |
|---|---|
| Arm will not move, dashboard says PROTECTIVE_STOP | `ArmPower` UNLOCK, after finding out what it hit. |
| Protective stop C157 seconds into a policy run | Targets stepped too fast for the servo loop. The streamer now limits velocity and acceleration. |
| Hand silent | Check its liveness on `/hand/state` and that the tool connector supplies 12 V. After a start (of the arm service, or the arm coming up) the hand node waits a minute and then cycles the supply by itself, up to three times; the arm service's log says so. After that, or for a hand that went quiet later: *Recover Hand* on the Robot page. `auto_recover` in Backdoor → Settings (the `hand` node) switches the automatic cycle off. |
| cuMotion fails every plan with `INVALID_INITIAL_CSPACE_POSITION` | Its base frame must be MoveIt's planning frame (`base_link`); it does not transform the planning scene. |

## Face, voice, audio

| Symptom | Cause and fix |
|---|---|
| Face window black | GL calls from a thread without the context. All drawing is on the main thread now. |
| `Say` succeeds, no sound | Wrong sink (`aplay` under PipeWire) or the sink is muted; the console shows volume and mute. |
| The assistant ignores typed text | Text on `/voice/text_in` needs the wake phrase; the console's box adds it. |
| "System program problem detected" after boot | apport reporting old crash files; the `display` phase turns it off. |

## Policies

| Symptom | Cause and fix |
|---|---|
| A run times out before its first step | The server was loading a checkpoint. Selecting the checkpoint already loaded is now a no-op, and a real switch gets four minutes. |
| The arm pauses at regular intervals during a run | Chunk refills on the request path. Use `--prefetch` (see [[Policies (VLA)|Policies]]). |
| The policy drives the arm somewhere absurd | Wrong pose frame (`ur_base` vs `ur_base_link`) or camera crops that differ from the dataset's. |
| Recordings are `.npz`, not LeRobot datasets | The runner is not under the LeRobot venv's Python. |

## Teleop and training

| Symptom | Cause and fix |
|---|---|
| The puck does nothing | TELEOP is off, or the arm is not up (the page's pills say which). `python3 -m rd_vla.spacemouse` shows whether the puck is read at all. |
| REC refuses | No dataset name or task, or teleop is off. The log line on the page says which. |
| The crop sliders are greyed out | The dataset already has episodes; a crop is fixed per dataset. Choose a new dataset name. |
| Stream Deck stays dark | It is switched off in the Backdoor page's *Stream Deck* section, or the `streamdeck` package is missing from the teleop's Python environment, or the udev rule is not installed. The teleop's log says. |
| Training dies at once with "No module named lerobot" | The run was started under a Python without LeRobot. The console uses `/opt/vla/bin/python` or `$RD_VLA_PYTHON`. |
| A script next to a file called `datasets.py` cannot import Hugging Face `datasets` | A script's own folder comes first on Python's path. The training scripts live in their own folder for this reason. |

## Launches and processes

| Symptom | Cause and fix |
|---|---|
| A launch ignores Ctrl-C / SIGINT | Started with `&` from a non-interactive shell. Use `provision/tools/launch_bg.sh`. |
| Nodes survive their launch | The launch was killed hard. Stop launches with SIGINT to the launch process only. |
| Launch tests fail only when run together | Shared ROS domain and fixed ports; run packages sequentially. |
| Live → Outside: Street or Satellite is lit but the ground stays the grid, or some squares stay empty | No fix yet (the note under the buttons says so: the map loads at the first fix, however rough); or the robot has no way to the internet, or the map's server did not answer: it is then left alone for 45 s and the empty squares are asked for again every 30 s. `rd_manager`'s log says "map tiles: the street map's server did not answer" without the address. Satellite squares that say "Map data not yet available" are Esri's own answer for a place it has no picture of at that zoom: lower `gps.map.satellite.zoom` in `robot.yaml`. If the GPS panel says the console needs a restart, restart `rd_manager` |
| The GPS never gets better than `gps` or `dgps` outdoors (no `rtk_float` / `rtk_fixed`) | Read the `ntrip:` lines in `rd_gps`'s log. "no login yet": the login file is not on the robot. "refused the login" (401): wrong name or password. "knows the login but will not serve it" (403): on onocoy the credential has to be enabled in its console and the account needs data credits; the relay asks again every five minutes. "corrections port is not open": the driver has not set the receiver up (is it plugged in?). "waiting for the receiver's first position": no fix at all yet. Connected and still no RTK: the antenna needs open sky, and the nearest base station may be too far |
