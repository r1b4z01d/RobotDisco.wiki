# Hardware

<img src="https://raw.githubusercontent.com/wiki/r1b4z01d/RobotDisco/images/robot.webp" width="260" align="right" alt="The robot: a wheelchair base, the body with the screen and LED panels, the lidar on top, the UR5e with the hand on the rear deck">

| Part | What | Link |
|---|---|---|
| Robot PC | NVIDIA Jetson AGX Orin devkit, JetPack 7.2.1, root on NVMe | |
| Base | differential drive, two drive wheels and four casters | |
| Motor controller | RoboClaw 2x15A, firmware 4.4.9 | packet serial on the Jetson's 40-pin header UART |
| Front lidar | Slamtec RPLIDAR S1 | USB serial |
| Back lidar | Slamtec RPLIDAR S2E | Ethernet (UDP) |
| 3D lidar | Velodyne | Ethernet |
| Depth camera | Intel RealSense D435, tilted up for faces | USB |
| Policy cameras | three identical UVC webcams: scene, wrist, side | USB, addressed by port |
| Arm | Universal Robots UR5e, PolyScope 5.21 | Ethernet |
| Hand | AmazingHand, 8 DOF, ESP32 on the tool flange | Wi-Fi (UDP), powered from the tool connector |
| Face | portrait display | HDMI / DP |
| LED panels | two matrix panels (64x48 in all) on a WLED controller | network |
| Audio | USB audio adapter and amplifier, USB microphone | USB |
| Gamepad | 8BitDo Ultimate 2C, drives the base | Bluetooth or its 2.4 GHz receiver |
| Arm teleop | 3Dconnexion SpaceMouse (wireless receiver), Elgato Stream Deck (15 keys) | USB |
| Battery | 10S10P lithium-ion pack, 42 V full | |
| GPS | Septentrio mosaic-X5 receiver with a Tallysman TW7972 antenna on the top plate's back right corner (`rd_gps`). RTK corrections come from onocoy's nearest base station until the home's own base antenna is up, fetched by the robot because the receiver's USB link has no way to the internet | USB: a network link (the receiver is 192.168.3.1 on it) and two serial ports |
| Battery monitor | Wemos D1 mini (ESP8266) + INA228 on the pack, with its own power switch (`firmware/RD_Battery_Monitor`) | Wi-Fi, a JSON datagram four times a second |
| GPU box | RTX 4090 workstation: training, Isaac Sim, a second console | Ethernet |

Everything sits on one isolated robot subnet with no route to the internet; provisioning needs a second uplink.
Addresses are in `config/robot.yaml`.

## Things worth knowing

- **Tool voltage is 12 V.** The hand's ESP32 and servos are fed from the UR's tool connector at 12 V. Never 24.
- **RoboClaw wiring:** header pin 8 (TX) to S1, pin 10 (RX) from S2, pin 6 ground, 3.3 V levels, `/dev/ttyTHS1` at
  115200, packet serial address 128, with a 1 s serial timeout saved on the board as a watchdog. The board's
  settings are saved with Motion Studio over USB. Details in [[Base and Navigation]].
- **Webcams have no serial numbers**, so they are addressed by USB port path. Moving a camera to another port
  changes which camera it is; `provision/jetson/usb-layout.png` shows the layout.
- **Gamepad buttons depend on the link.** Over Bluetooth the deadman (RB) is button 7 and turbo (LB) is 6; on the
  2.4 GHz receiver they are 5 and 4. The name and the numbers sit together in `robot.yaml`.
- **The S1 lidar has an intermittent range fault** (every range too long by a step that comes and goes). The
  software measures the error on every scan against the robot's own wheel housings; see [[Perception]].
