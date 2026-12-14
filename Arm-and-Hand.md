# Arm and Hand

```
ros2 launch rd_arm arm.launch.py                         # robot
ros2 launch rd_arm arm.launch.py sim_mode:=true          # mock arm, fake dashboard, fake hand
ros2 service call /arm/power rd_interfaces/srv/ArmPower "{command: 1}"     # STATUS 0, POWER_ON 1, POWER_OFF 2, UNLOCK 3, SHUTDOWN 4
ros2 action send_goal /wave rd_interfaces/action/Wave "{motion: wave, return_to: home}" --feedback
ros2 service call /hand/close std_srvs/srv/Trigger
ros2 topic pub /hand/curls std_msgs/msg/Float32MultiArray "{data: [0.5, 0.5, 0.5, 0]}"
```

## The arm

![The UR5e reaching for a toy on a shelf, the hand open](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/pick.jpg)

The UR driver's controller manager is always running, under the `/ur5e` namespace, in headless mode (PolyScope in
remote control). `ArmPower` powers the arm up through the dashboard, clears a protective stop or fault, and
resends the control program.

**Calibration.** Each UR has its own factory kinematics. Extract them once with the arm powered
(`ros2 launch ur_calibration calibration_correction.launch.py robot_ip:=<arm> target_filename:=/mnt/data/ur5e_calibration.yaml`);
when that file exists (`arm.kinematics_file` in `robot.yaml`) the driver, the robot model and MoveIt all use it.
Until then the nominal UR5e is used and the driver warns that it does not match.

**Planned motion** goes through MoveIt on the whole-robot model: the chassis, lidars, platform and hand are
obstacles, and a keep-out box over the body stops anything passing above it. OMPL is the default planner; Isaac ROS
cuMotion is available with `cumotion:=true`.

**The `Wave` action** plans to a recording's first sample, plays the recording as one trajectory with a finger
wiggle, and plans back to `home`, `start`, or nowhere. Recorded motions are JSON files; named poses are in
`config/poses.yaml`.

**Streaming** (`/arm/stream`, then `/arm/target_pose` or `/arm/target_joints`) is how policies and teleop move the
arm: IK once per new target, then a critically damped follower at 125 Hz with velocity and acceleration limits.
The limits matter: an earlier version stepped the joints from rest to speed in one tick and the UR stopped with
C157 (collision detected) three seconds into a policy run.

## The hand

<img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/hand.jpg" width="240" align="right" alt="The back of the AmazingHand on the arm's flange, with its small display">

The AmazingHand has four fingers of two servos each (servos 1-2 the index, 3-4 the middle finger, 5-6 the pinky, 7-8 the thumb; the four curl channels are in that order), driven by an ESP32 on the tool flange. `hand_node` talks to
it over UDP with a liveness probe and exposes `/hand/curls`, `/hand/offsets` (abduction), `/hand/state` and
open / close / wiggle services. The firmware and CAD are in `firmware/AmazingHand` (a submodule).

**Gestures and the mirror.** The wave server also plays the tail's gestures by name (thumbs up, point, fist bump,
high five and others: `rd_arm/gestures.py`), with the hand held out over the robot's top and every sample checked
against the body before the arm leaves. The planner keeps the arm and the hand (a box in the URDF) out of two boxes,
the body, the lidar on it and the GPS antenna at their real size plus 3 cm (`rd_arm/config/keepout.yaml`): anything else put on top
of the robot needs a box there.
For `mirror` the arm holds the hand up and `rd_arm/mirror.py` copies the fingers of a hand held up to the camera,
using MediaPipe's hand landmarker in its own venv (`provision/setup_handtrack.sh`). The camera is read and the tracker
runs only while the mirror is on; no picture is kept. The arm package's README has the details.

The hand is powered from the UR's tool connector at **12 V**. Nothing in the software sets that voltage;
PolyScope keeps it.

## Safety

- Clear the area before powering the arm; a wave sweeps well outside the robot's footprint.
- HALT on the console cancels navigation, a running policy, a wave and speech, and stops arm streaming. The UR's own emergency stop is the real one.
- After a protective stop, find out why before unlocking.
