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

## The loop

```
teleoperate and record  ->  copy the dataset to the GPU box  ->  train  ->  send the checkpoint to the robot  ->  run it
     (robot, [[Teleop and Recording]])        (console, Datasets tab)    (Models tab)      (Models tab, "-> robot")      (RunPolicy)
```

Recording is on its own page: [[Teleop and Recording]].

## Training and moving things (GPU box console)

![The Models tab: each trained checkpoint with its policy, dataset, steps and size, and the button that sends it to the robot](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/console-models.jpg)

- **Import a dataset from the robot:** Datasets tab, "add", the dataset's name on the robot. It is copied with rsync
  over ssh from the robot's data disk.
- **Train:** the dataset's Train button. SmolVLA is a fine-tune of `lerobot/smolvla_base`; the run goes to
  `outputs/train/<dataset>_smolvla[_n]` with a log the Models tab follows. It runs under the LeRobot venv's Python
  (`/opt/vla/bin/python`, or `$RD_VLA_PYTHON`), in a systemd user unit with a memory cap, one run at a time.
  Re-grasp stretches flagged while recording are oversampled when they are rare (`trainers/train_regrasp.py`).
- **Send a checkpoint to the robot:** the model's "-> robot" button copies the newest checkpoint's
  `pretrained_model` folder (about 0.9 GB) to the robot and makes it the one the robot serves.

A 30-step run on an RTX 4090 with batch size 4 takes a few seconds and is a good way to check the path before a
real run of several hours.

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
