# Web Console

`rd_manager` is the one console: FastAPI and rclpy in one process, on port 8092 on the robot and 8081 on the GPU
box.

```
manager --port 8092                                              # the robot
manager --port 8081 --no-ros --robot-url http://<robot>:8092     # the GPU box: data tabs local, robot tabs remote
ros2 launch rd_manager manager.launch.py sim_mode:=true          # the rig
```

![The Datasets tab: the datasets on the left, a dataset's episodes with their ratings, and an episode replayed from its three cameras](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/console-datasets.jpg)

*The Datasets tab on 2026-12-06; the header has been rearranged since.*

**HALT** is the red button in the top right corner of the header, in the same place on every view and above anything that opens over the page; Escape pressed twice does the same from anywhere in the console. It cancels driving, a route, a policy run, a gesture, speech and the arm stream and sends zero velocity. It only stops: nothing is resumed by pressing it again. A page opened in its own tab (the 3D view, the route editor, Backdoor) keeps its own HALT button.

The **health indicator** at the right of the header is green, amber or red with a few words ("Base locked +2"). A click opens the list: driving, arm, hand, battery, cameras, map, services and GPS, each with what is the matter in plain words, the button that deals with it (Stow arm, Drive anyway, or the page that has the controls) and the raw message one click further. Grey means off or not in use. A locked base is in this list; the only bar across the page is the red one while the arm guard is overridden.

Live's **activity log** folds a problem that keeps repeating into one row: "Arm unreachable since 13:23 · 140 times", with the button that leads to its controls and the last raw line under it on a click. Ordinary lines stay as they are.

The GPS chip is in the header only while the fix is good enough to mean something (within 10 m, so outdoors); the health list has the GPS line at all times. On a touch screen every button, tab and drop-down is at least 44 px to hit (`static/touch.css`, loaded by every page); with a mouse the tables stay dense.

On Datasets and Evals the grip between the list and the player is dragged to give either more room (double-click for the usual split; kept per view in the browser). A column whose every row says the same thing (the task, the exposure, the landmark) is said once above the table and put away. The Evals rating column says how many of the model's runs are rated; a click on it brings those to the top.

Delete and Forget are in each card's "⋯" menu (datasets, models, maps, landmarks, tags, people), each with its confirm; a table row keeps its `del` in reach, grey until the pointer is on it. Deleting episodes offers Undo for a few seconds (the version before is the dataset's `.bak`). The other deletes remove the files and cannot be taken back.

Live's 3D view has three presets under its layer switches, below Follow Robot, Driving, Mapping and Debug: each presses the switches it names and leaves the rest. The line on the picture says what is the matter (the robot not on the map, a sensor with no data, a zone alert, what navigation is doing); the numbers (pose, point counts, TF and frame rates) are there only with Nerd Stats on. A camera tile with no picture says why.

Colours mean one thing everywhere (`static/system.css`, loaded by the console and every page in it): green is healthy or running, amber needs attention, red is a fault, grey is off or stopped. The same file names the two fonts, a sans-serif for words and a monospace for values, both with even-width digits.

The header groups the views by what you are doing: **Live** (Inside, Outside), **Places** (Maps, Landmarks, Anchors), Folks, **Skills** (Overview, VLA Teleop, Datasets, Models, Evals) and Services. The area of the view that is up shows its views, its own name in the accent colour and the view picked in it in white; a click on another area opens the view last used there. Every view keeps its `#hash`. Backdoor has no tab: the title opens it.

Every on/off switch in the console is a **chip**: a rounded pill, an outline while it is off and filled while it is on (one rule in `static/system.css`). The header's **battery** is a cell that is as full as the pack with the percentage beside it; the voltage, the current and the temperature are on a card under it while the pointer is on it.

| Tab | What it does |
|---|---|
| Live | the 3D view (map, pose, costmaps, robot model, TF, scans, the Velodyne cloud), on a background the colour of the map's own edge (white, or black with Invert Map on); click-to-go Nav2 goals, initial pose, the drive pad; a text box that talks to the voice assistant as if it had been heard |
| Live → Outside | the same view with the house's map put away: the robot, what its sensors see around it and the local costmap on a plain grid, and a GPS panel with the kind of fix, the satellites, the receiver's own error estimate and the path it has taken, north up, in metres from where it began. It only changes what is drawn: no map is activated and nothing restarts. The page is never given the position itself, and with one antenna there is no heading while the robot stands still. The path starts at the first fix good to 5 m. **Street** and **Satellite** lay a map on the ground in place of the grid: OpenStreetMap's street map (zoom 18, about 300 m each way) or an aerial picture (Esri World Imagery, about 0.5 m a pixel, the same 300 m each way; on trial since 2026-12-06, its terms for use without an ArcGIS key are not confirmed. Without the `satellite` block in `robot.yaml` it is the open USGS National Map: United States only, about 2 m a pixel), with the path drawn on it and the view pulled back to look straight down, north up; a click on the lit one goes back to the grid and the view from before. Before the path has begun (indoors) the map is placed by the roughest fix that will do and a ring shows how far off it may be. The map is centred on where the path began: **Reset Path** re-centres it. Which way the robot faces on the map is not known (one antenna), so what the sensors draw around it is not turned to north. The tiles are fetched by the console on the robot, two at a time and only while Outside is open with a map on (a map server that does not answer is left alone for 45 s and never holds up the rest of the console), and kept on the robot (`<data>/map_tiles`); the page asks for them by their offset from a point it is not told, so it still holds no coordinates. It does mean the map services (openstreetmap.org, and arcgisonline.com or nationalmap.gov) see requests for the tiles around the robot. Sources, zoom and credit: `gps.map` in `config/robot.yaml` |
| Maps | SLAM a new map or continue one, a drawing editor, keep-out zones, activate a map |
| Landmarks | named places with a photo and the tasks that happen there |
| Anchors | the taught AprilTags that put the robot back on the map when a camera sees one: teach the tags in view, see which are in view now, forget one. Each tag is a square with the picture of that tag (tag36h11, drawn by the console: `GET /api/apriltags/picture/<n>.svg`), so the paper on the wall can be matched to its square by eye; a tag a camera sees that is not taught yet is there too, greyed |
| Routes | the route editor and runner: waypoints with pauses, speech and policy runs |
| Folks | the people the face knows: rename, delete, reset the greeting, wink |
| Panels | a live preview of the LED matrix panels |
| Services | supervisor units: start, stop, restart, logs |
| VLA Teleop | the teleop and recording page: SpaceMouse on/off, REC / SAVE / DISCARD, freedrive, cameras, exposure, crops, ratings, and the Ask How It Went chip that has the robot ask by voice how each take and run went (see [[Teleop and Recording]]); the arm / hand / policy page is one link away |
| Hand | finger curls, abduction, speed, gestures, presets |
| Skills | one card per thing the robot can be asked to do, by its instruction: the success rate (of the model a spoken request runs, with how many runs it stands on and how many a person judged), the last runs as marks, the landmark task that asks for it, its data and each model's own score. The links open Datasets and Evals on the right entry |
| Backdoor → Settings | every setting of every running node, asked of the nodes themselves, so Nav2, the collision monitor and whatever a package adds are there without a list kept by hand; and `config/robot.yaml`. Headings: Voice & Sound, Face & People, Arm & Hand, Driving: Base & Collision, Driving: Navigation, Sensors, Skills, Outside, Console, Other, Robot File; a find box and a Changed Only chip. Enter in a box sets the value on the running node and keeps it for every start after; Reset drops what was kept. See [[Services and Deploy]], "Settings kept from the console" |
| Datasets, Models, Evals | LeRobot datasets (import from the robot, train), training runs (send a checkpoint to the robot) and eval records; mostly used on the GPU box |

The header shows the speaker's volume and, once the battery monitor is sending, the pack's percentage, voltage
and current, and, once the GPS unit is running, the kind of fix and the satellites it uses (never the position). The activity bar at the bottom shows what the robot is doing and the outcome of the last request.

![The Evals tab: the models on the left with their runs and success rates, a model's runs with pass or fail, a rating and notes](https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/console-evals.jpg)

*The Evals tab on 2026-12-06.*

## Under the hood

| File | Does |
|---|---|
| `server.py` | every HTTP route; `/ws` streams pose, navigation state and scans at 5 Hz |
| `ros_bridge.py` | the live state and the actions; subscribes to cameras, scans, clouds and TF only while a page needs them |
| `routes.py` | the route format and its runner over FollowWaypoints, `RunPolicy` and `Say` |
| `supervisor.py` | supervisord over XML-RPC |
| `panels.py` | one shared connection to the WLED's pixel stream, relayed to every open tab |
| `static/` | the pages; three.js is vendored, nothing loads from the internet |

The console has no login. It is meant for an isolated robot network; do not expose it.
