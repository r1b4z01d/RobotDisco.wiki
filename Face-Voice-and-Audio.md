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

![The face on the portrait display: two eyes and a mouth](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/face.jpg)

An OpenGL window on the portrait display: eyes that follow whoever is in view, a mouth driven by the speech, idle
gestures. Face recognition (ArcFace, in its own venv) keeps a gallery that learns strangers; the console's Folks
tab names them.

The greeting: hello by name through `Say`, plus a `Wave`; a wink for someone who was here within the hour; and a
beating heart on the LED matrix panels for anyone it knows.

### Expressions

![The Backdoor's Expressions section: the face's gestures, the panel pictures and the arm's gestures in three lists](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/console-expressions.jpg)

*The Expressions section on 2026-12-06 (the header has changed since, and Number is newer).*

The console's Backdoor page has an *Expressions* section with three lists: **Face** (the wink and the fifteen mouth
gestures), **Panels** (the heart, the sound effect, the Christmas tree and eleven pictures) and **Tail** (the arm's
wave and its gestures), side by side and in alphabetical order. Every row has a small picture and its name; a click on the
name switches doing it by itself on or off (underlined: on), a click on the picture does it now, whatever the switch
says, and hovering over a row says what it is. A Tail picture moves the arm, so it asks first. The switches are kept on
the robot across restarts.

The Backdoor page's *WLED* section has the panel controller's own settings: on and off, the global brightness, effect,
palette, colour, speed, intensity and its presets, with a link to the WLED's own page. The brightness is the WLED's
master brightness, so the pictures the robot draws follow it too; the console keeps the value and puts it back after
the WLED restarts. An effect, palette or colour picked there lasts until the WLED restarts in its boot preset.

| | Panel picture | Comes up by itself |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/tick.gif" height="64" alt="tick"> <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/cross.gif" height="64" alt="cross"> | Tick / Cross | a drive or an arm task ends well / fails |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/question.gif" height="64" alt="question"> | Question mark | it did not understand what was said |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/listening.gif" height="64" alt="listening"> <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/thinking.gif" height="64" alt="thinking"> | Listening / Thinking | after its name while it waits for the rest / while it works out an answer |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/battery.gif" height="64" alt="battery"> | Battery | for 5 s a minute at 15 % and under, filled to the charge; and while it answers a question about its battery |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/arrows.gif" height="64" alt="arrows"> | Arrows | while the wheels turn: each side's chevrons run the way that side moves (the panel the LED controller calls Left is on the robot's right side: the panels are named as seen facing the robot) |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/zzz.gif" height="64" alt="zzz"> | Zzz | after 10 minutes with nothing going on |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/stop.gif" height="64" alt="stop"> | Stop | something is inside the collision monitor's stop polygon (standing or driving), and after HALT |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/number.png" height="64" alt="number"> | Number | with the arm's Count: 3, 2, 1, each as it is said and the fingers show it |
| <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/sound.gif" height="64" alt="sound"> <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/tree.gif" height="64" alt="tree"> <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/disco.gif" height="64" alt="disco"> | Sound, Christmas tree, Disco ball | while music plays: **one of the three**, picked with their radio buttons (the panels' own sound effect to begin with) |

The heart, for anyone the face knows: <img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/panels/heart.gif" height="64" alt="heart">

A picture covers the panels' own effect only while it shows; afterwards they carry on as they were. The pictures go
to the LED controller as whole frames (DDP): sent packet by packet they tore.

| Tail | What the arm does |
|---|---|
| Wave | the recorded wave; by itself with the hello for someone it knows by name |
| Receive | holds the hand out flat over the robot, palm up, for ten seconds; put something in it and the hand closes on it and stays closed |
| Deliver | holds what is in the hand out over the robot, palm down, for ten seconds; tap the hand and it opens. Not tapped, it goes back still holding it |
| Raise the roof | palm up with the thumb out flat, pushed up and down, on the music's beat |
| Thumbs up | a fist with the thumb up and out to the side, held for three seconds |
| Point | the index finger out, pointing ahead (the arm's `point:<bearing>` points anywhere) |
| Fist bump | holds a fist out, palm down, for ten seconds; bump it and the fingers burst open |
| High five | holds the open hand up for ten seconds; slap it and it goes up |
| Groove | the raised hand sways from side to side, on the music's beat |
| Count | a count down: a fist, then three fingers, two, one, counted aloud ("three, two, one") with the same number on the LED panels |
| Mirror | holds the hand up for half a minute; its fingers copy a hand held up to the camera (within about 1.3 m): how far each is curled, and how far they are spread apart |

Groove and Raise the roof sway on the music's beat: `rd_audio`'s beat tracker hears what the robot is playing
(or, when it plays nothing, the room through the microphone) and gives the tempo and where the beats fall on
`/audio/beat`. From 90 to 180 BPM a Groove sway takes two beats, the hand at one end of its swing on every beat; Raise the
roof pushes up on every beat (up to about 145 BPM, every other beat past that). Both get smaller the faster
the music. The header's run length sets how long the two go on (their own length: about 10 and 6 seconds). With no steady beat the two sway at their own speed. The tracker's readout and
its switch are at the right of the Expressions title bar: off, it listens to nothing.

The gestures go on a click only. The hand is held out over the robot's own top, inside its footprint, and they are refused
while the robot drives or while teleop or a policy has the arm (`rd_arm/gestures.py`, the arm package's README).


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

**How did that go?** After a policy run or a recorded take the robot can ask for a rating of one to five and any
notes, answered with no wake phrase (`rd_voice/debrief.py`; the manager decides when and keeps the answers,
`rd_manager/after_run.py`). It is switched on with the Ask How It Went chip on the VLA Teleop page: see
[[Teleop and Recording]]. Topics: `/voice/debrief` in, `/voice/debrief_result` out.
