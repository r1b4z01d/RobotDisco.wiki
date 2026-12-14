# Teleop and Recording

Demonstrations are recorded by driving the arm with a **3Dconnexion SpaceMouse** (or by hand, in freedrive) while
`rd_vla`'s teleop node writes LeRobot episodes. The console's **VLA Teleop** tab is the control surface; a Stream
Deck gives the same controls as keys. The gamepad plays no part: it drives the base.

## The page

Open the VLA Teleop tab, or `/teleop/` on the robot's console.

| Control | Key | Does |
|---|---|---|
| TELEOP ON / OFF | `t` | the SpaceMouse moves the arm only while this is on |
| REC | `r` | start an episode (needs a dataset name and a task) |
| SAVE / DISCARD | `s` / `d` | write the episode, or drop it |
| HOME | `h` | arm to its home pose; teleop goes off first |
| FREEDRIVE | `f` | move the arm by hand; the recording stores where the arm actually is |
| +GRASP | `g` | flag a stretch where the grasp missed and was retried (press again when it holds) |
| open / close | hold | the whole hand, slowly |
| stars, notes | `1`..`5` | rate and annotate the last saved episode |

Also on the page: the three policy cameras (hold the scene or side picture to see the whole frame with the crop
drawn in), exposure keys (auto / - / + / lock, all cameras or one, with each camera's brightness), crop sliders, the
arm's pose, and a log.

**Crops** are free until a dataset has its first episode, then fixed for that dataset and written into it
(`meta/capture.json`). Datasets and the policies trained on them must agree on the crop.

**Exposure:** lock it before recording so every frame of a dataset is exposed alike. Auto exposure meters the whole
frame and changes as the hand enters the view.

### Ask How It Went

With the **Ask How It Went** chip on (in the Last saved card; off until you switch it on, and kept across restarts),
the robot asks out loud when a take is saved and when a policy run ends: "How was that take, one to five?", then
"Any notes?". Answer with no wake phrase.

| You say | What is kept |
|---|---|
| a number, one to five | the stars: the take's in its dataset's `meta/annotations.json` (this page and Datasets), a run's in its `eval.json` (Evals) |
| anything it cannot make out as a number | it asks once more, then leaves it unrated |
| "skip" | nothing |
| after "Any notes?": what you say next | the notes, as Whisper wrote them down; "no" is no notes |
| nothing for 12 seconds | what was answered so far stands |

An order said with the wake phrase ends the question and is carried out. Starting the next take or the next run
ends it too. Nothing is asked with the microphone muted, about a run that never took a step, or about anything that
ended while the chip was off. A take still being written when you answer gets its stars and notes once it is on disk.
The Stream Deck's stars and the page's own stars and notes work as before; whichever comes last stands (voice notes
on a run are added beside notes already typed).

## The SpaceMouse

![The robot's top: the SpaceMouse and the Stream Deck beside the lidar](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/top.jpg)

Read straight from Linux hidraw; no driver or Python package is needed, only the udev rule provisioning installs.
`python3 -m rd_vla.spacemouse` prints the axes and buttons without moving anything.

The puck moves the tool in the arm's base frame; its two buttons close and open the hand. Speeds, the axis map and
the deadband are parameters of the node. Every commanded target is limited to a small step from where the tool is,
kept inside a workspace box, pushed out of a no-go box over the robot's own body and kept above a floor height
(`arm.workspace` in `robot.yaml`).

## The Stream Deck

A 15-key deck plugged into the robot lights up by itself (it needs the `streamdeck` Python package in the teleop's
environment, which provisioning installs).

```
row 1   REC (+GRASP while recording) | HOME (SAVE) | FREEDRIVE (DISCARD) | recover the arm | teleop off
row 2   open the hand | open finger 1 | 2 | 3 | 4          (held)
row 3   close the hand | close finger 1 | 2 | 3 | 4        (held; after a save: 1..5 stars for 30 s)
```

Fingers are numbered as they sit on the hand, thumb first: 1 thumb, 2 index, 3 middle, 4 pinky.

While teleop is off the same keys are the robot's remote: teleop on, speaker mute, volume down and up, HALT, the
microphone, six landmarks (press, then press again within three seconds to go) and the music's previous, play and
next. After a policy run, PASS and FAIL come up for fifteen seconds.

While a policy run has the arm, the keys that would take it away are refused and drawn dim: teleop on, HOME and
switching freedrive on. HALT and the off key always work.

The Backdoor page's *Stream Deck* section has one switch for the whole deck and a picture of its fifteen keys as they
are now. Switched off, every key is dark and does nothing, HALT included, until it is switched on again; the choice is
kept across restarts. The picture is only a picture: keys are pressed on the deck itself. With no deck plugged in it
shows what the keys would be.

## Without the page

```
ros2 param set /vla_teleop dataset tigger_2
ros2 param set /vla_teleop task "Grab and hold tigger"
ros2 service call /teleop/enable std_srvs/srv/SetBool "{data: true}"
ros2 service call /teleop/episode/start std_srvs/srv/Trigger
ros2 service call /teleop/episode/save std_srvs/srv/Trigger
```

## What is written

A LeRobot v3 dataset under the robot's data disk (`outputs/datasets/<name>`): three camera streams, the 16-D state,
and as the action the pose and finger curls that were commanded (in freedrive: the pose the arm was at). Beside it,
outside the LeRobot schema: `meta/annotations.json` (rating, notes, grasp count and re-grasp ranges per episode) and
`meta/capture.json` (crops and rotations).

## Recovering things

- **Arm in a protective stop:** the arm-recovery button on the page (or the deck's key) unlocks it and resends the
  control program. Find out what it hit first.
- **Hand not answering:** the hand power-cycle button switches the tool connector off for two seconds and back on
  at 12 V.
