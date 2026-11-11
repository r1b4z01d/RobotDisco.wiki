# Simulation

`rd_sim` runs the robot in **Isaac Sim 6.2** on the GPU box: the robot from `rd_description`, walls built from
the active navigation map, the two 2D lidars, the 3D lidar, the RealSense and the three webcams, and a ROS 2
bridge publishing the same topics the robot does. The whole stack runs against it unchanged.

```
ros2 run rd_sim export_urdf /tmp/robot_disco.urdf
~/isaacsim-venv/bin/python src/rd_sim/scripts/isaac_scene.py --urdf /tmp/robot_disco.urdf [--headless]
                                                # about 100 s, ends with "ROS 2 bridge up"
ros2 launch rd_sim sim.launch.py                # the robot's stack against it, in a second shell
ros2 launch rd_sim sim.launch.py vla_backend:=smolvla vla_ckpt:=<run>     # with a real policy on the GPU
```

Then open the console on port 8092.

## Which map

The repository carries only `demo`, a synthetic three-room map. The sim builds its walls from the active map of the
maps folder, which is `$RD_MAPS_DIR` if set and the package's `maps/` otherwise. To simulate your own space, point
`RD_MAPS_DIR` at a folder with your map and its `active_map` file. Unset it for `colcon test`: the tests expect the
demo map.

## Rules that save an afternoon

- **Start the sim before the stack, every time.** The stack seeds AMCL at the spawn pose; a sim whose robot has
  already driven somewhere leaves Nav2 boxed in by walls that are not where the map has them.
- **Give the sim a long lifetime** if you wrap it in `timeout`. A dying sim looks exactly like a robot that
  stopped answering drive commands.
- **The scene needs a light.** Without one every RGB camera renders black while depth and lidars look fine.
- **Use another `ROS_DOMAIN_ID` for tests** while a sim runs.

## Checks

| Script | Measures |
|---|---|
| `scripts/sim_truth_check.py` | AMCL and both lidars against the sim's ground truth |
| `scripts/grid_kidnap_test.py` | the grid localizer recovering a kidnapped robot |
| `scripts/isaac_percep_check.py` | cuVSLAM against odometry, nvblox's ESDF against the lidar |

Use the truth check before blaming a lidar for a phantom obstacle: in one case both lidars matched the map to a
median of 5 mm while AMCL had drifted 0.33 m.

The policy does not find its object in the sim (the cameras show the sim room), so a policy run there is a
pipeline check, not a success rate.
