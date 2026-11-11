# Perception

```
ros2 launch rd_perception perception.launch.py                      # lidars + RealSense + webcams
ros2 launch rd_perception perception.launch.py isaac:=true apriltag:=true
ros2 launch rd_perception perception.launch.py sim_mode:=true       # no drivers, a fake tag detector
```

## Topics

| Topic | Source |
|---|---|
| `/rp_s1_lidar/scan_filtered` | front RPLIDAR S1 -> range correction -> body polygon + speckle filter |
| `/rp_s2e_lidar/scan_filtered` | back RPLIDAR S2E -> filter |
| `/velodyne_points`, `/velodyne/scan` | the Velodyne |
| `/camera/camera/color/image_raw`, depth, point cloud | RealSense D435 |
| `/cameras/{scene,wrist,side}/image` | the three webcams, rotated upright and cropped |
| `/tags/detections` | AprilTags, as `rd_interfaces/TagDetectionArray` |

## Lidars

The scan filters remove the robot's own body from each scan. They need the robot's TF: started alone, the lidar
launch publishes no `scan_filtered` until `robot_state_publisher` runs.

**The S1's range fault.** This unit sometimes reads every range too long by a fixed step (0.16 m and 0.33 m have
been seen), and the fault comes and goes. A constant correction would be wrong half the time, so
`scan_range_offset` measures the error on every scan: the lidar always sees the two drive-wheel housings at a known
range (`sensors.rplidar_s1.body_reference` in `robot.yaml`), and the difference is applied to the whole scan. It
follows the fault within two seconds each way.

## Cameras

The three policy webcams are identical and have no serial numbers, so they are opened by USB port path.
`image_rotate` turns each upright and cuts the scene and side views to the squares the policies were trained on
(540x540; the wrist stays 960x540). Datasets and checkpoints depend on these crops: change them and old
checkpoints stop working.

The RealSense is mounted tilted up, for faces. Its depth sees walls only above about 0.6 m and never the floor.

## AprilTags

Isaac ROS AprilTag (GPU) detects `tag36h11` tags in the RealSense colour image; `tag_adapter` converts the
detections to the project's own message and turns the tag axes to a z-up frame. `rd_nav`'s corrector uses them to
relocate the robot. The room needs light: the detector finds nothing in a dark room.

## Optional Isaac ROS layers

All off by default, each behind a launch argument of `isaac.launch.py`:

| Argument | Layer | State |
|---|---|---|
| `apriltag` | rectify + AprilTag | in use on the robot |
| `grid_localizer` | global localisation of a lidar scan in the map | validated in Isaac Sim |
| `nvblox` | 3D reconstruction, ESDF slice for the costmap | validated in Isaac Sim; does not install on the Jetson yet |
| `visual_slam` | cuVSLAM on the stereo IR pair | validated in Isaac Sim |
