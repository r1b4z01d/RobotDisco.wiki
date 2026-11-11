# Policies (VLA)

`rd_vla` records demonstrations, serves a trained policy and runs it on the arm. Training itself is LeRobot's, on
the GPU box.

```
ros2 launch rd_vla vla.launch.py                       # robot: server + runner + teleop
ros2 launch rd_vla vla.launch.py backend:=fake         # scripted policy, no GPU
ros2 action send_goal /run_policy rd_interfaces/action/RunPolicy \
  "{task: 'pick up tigger', checkpoint: tigger_1_merged_smolvla_1, max_seconds: 60, record: true, done_when: closed}" --feedback
python3 -m rd_vla.infer_server --backend fake          # the server alone (no ROS)
```

## The contract

| | Shape | Meaning |
|---|---|---|
| Action | 10-D | end-effector pose (position + rotation vector) and 4 finger curls |
| State | 16-D | the same pose, the arm joints, the hand |
| Images | 3 | scene and side 540x540, wrist 960x540 |

Poses are in `ur_base`, the UR controller's own base frame. The URDF's `ur_base_link` is that frame turned 180
degrees about Z; a policy fed the wrong one steers 0.3 m off.

## Pieces

| Piece | Does |
|---|---|
| `infer_server.py`, `wire.py`, `backends/` | observation in, action out, over loopback TCP; backends `fake`, `smolvla`, `groot` (planned); `select` switches checkpoints |
| `chunks.py` | the action-chunk queue with a background refill |
| `observer.py` | builds the state and images from topics and TF |
| `policy_runner.py` | the `RunPolicy` action: select the checkpoint, go home, stream, loop at the dataset's rate with step and workspace clamps, stop by grasp, timeout or cancel, record, write the eval |
| `recorder.py` | writes LeRobot v3 episodes |
| `teleop.py` | gamepad to arm and hand targets |
| `checkpoints.py`, `evals.py` | `run[@step]` resolution and the eval registry |

## Chunks, prefetch and RTC

SmolVLA predicts 50 actions at a time. Computing a chunk takes about 0.14 s on an RTX 4090 and 0.73 s on the
Orin, which is nine control steps at 12 Hz.

- `--n-action-steps N` executes only the first N actions of a chunk before looking again.
- `--prefetch --prefetch-at K` computes the next chunk in a thread once K + 1 actions are left and skips the
  actions that played meanwhile, so no step waits. K must cover a forward pass in steps: 2 on the 4090, 10 on
  the Orin.
- `--rtc` (Real-Time Chunking) pulls each new chunk towards the unplayed tail of the previous one so the seam
  blends.
- `--num-steps` lowers the denoising steps: faster, coarser.

On the robot the server is its own supervisor unit, started on demand for a run and stopped after five idle
minutes, because it holds GPU memory the rest of the robot can use.

## The interpreter

The server and runner run under the LeRobot venv's Python (`/opt/vla/bin/python`). The venv sees the system
packages but must own its scipy: Ubuntu's is built for numpy 1 and fails under the venv's numpy 2.
