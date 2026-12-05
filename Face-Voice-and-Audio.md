# Face, Voice and Audio

## Audio (`rd_audio`)

The robot has one voice and one speaker. The `Say` action turns text into speech (Kokoro, with espeak as a
fallback), plays it, and streams the samples to `/mouth/audio` so the face's mouth moves with it. A watchdog keeps
the USB audio adapter the default sink.

```
ros2 action send_goal /say rd_interfaces/action/Say "{text: 'hello there'}"
ros2 param set /say_server volume 0.6
```

Playback uses `paplay`: under PipeWire, `aplay`'s default device ignores the chosen sink.

## Face (`rd_face`)

An OpenGL window on the portrait display: eyes that follow whoever is in view, a mouth driven by the speech, idle
gestures. Face recognition (ArcFace, in its own venv) keeps a gallery that learns strangers; the console's Folks
tab names them.

The greeting: hello by name through `Say`, plus a `Wave`; a wink for someone who was here within the hour; and a
beating heart on the LED matrix panels for anyone it knows.

### Expressions

The console's Backdoor page has an *Expressions* section with three lists: **Face** (the wink and the fifteen mouth
gestures), **Panels** (the heart, the sound effect, the Christmas tree and ten pictures) and **Tail** (the arm's
wave). Every row has a small picture, a switch for doing it by itself, and a trigger that does it now whatever the
switch says. The switches are kept on the robot across restarts.

| Panel picture | Comes up by itself |
|---|---|
| Tick / Cross | a drive or an arm task ends well / fails |
| Question mark | it did not understand what was said |
| Listening / Thinking | after its name while it waits for the rest / while it works out an answer |
| Battery | for 5 s a minute at 15 % and under, filled to the charge |
| Arrows | while the wheels turn: each side's chevrons run the way that side moves |
| Zzz | after 10 minutes with nothing going on |
| Stop | something is inside the collision monitor's stop polygon (standing or driving), and after HALT |
| Disco ball | while music plays (switched off to begin with: the panels already run a sound effect then) |

A picture covers the panels' own effect only while it shows; afterwards they carry on as they were.


```
ros2 launch rd_face face.launch.py                    # the GL window, face recognition
ros2 launch rd_face face.launch.py sim_mode:=true     # headless renderer on /face/image
ros2 topic pub --once /face/set_person_name std_msgs/msg/String "{data: 'Alex'}"     # name the person in view
```

**Faces on a screen are not learned.** A stranger is enrolled only when the RealSense depth shows a head standing in
front of its background. A face that is part of one flat surface (a television or a picture, also seen at an angle),
or whose real width is not a face's, is skipped (`rd_face/liveness.py`). Known people are still recognised anywhere.
The depth image is subscribed only while a stranger is in view.

All GL drawing happens on the main thread: drawing from executor threads, where the context is not current, gives
a black window while the logs look healthy.

The gallery holds photos and embeddings of real people. It lives on the robot's data disk, never in the
repository.

## Voice (`rd_voice`)

"Robot Disco, ..." Whisper listens (faster-whisper on the CPU), the wake phrase gates what is acted on, and the
brain answers: rules first, then a language model with the skills as tools.

| Skill | |
|---|---|
| clock, weather, news | the forecast location is `site:` in `robot.yaml` |
| music, volume | plays files from the data disk (ffplay, or `gst-play-1.0` where ffmpeg has no ffplay) |
| Home Assistant | lights and switches, once its address and a token are set on the console's Backdoor page |
| navigation | "go to the hallway" -> `GoToLandmark` |
| landmark tasks | "pick up Tigger" -> drive to the task's landmark, then `RunPolicy` |

The language model is Claude when an API key is present, otherwise a local Ollama model (on the GPU box if
reachable, else the small one on the robot). Keys go in `~/.robot_face/voice.env`, not in the repository; the
Home Assistant address, token and spoken names are written there by the Backdoor page's Home Assistant card.

```
ros2 topic pub --once /voice/text_in std_msgs/msg/String "{data: 'robot disco what time is it'}"
```

The console's Live tab has a text box that does the same and adds the wake phrase for you.
