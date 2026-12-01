# ESP32 Camera Surveillance Car

![ESP32-CAM](https://img.shields.io/badge/-ESP32--CAM-2b2b2b?style=flat-square) ![C++](https://img.shields.io/badge/-C++-2b2b2b?style=flat-square) ![WebSockets](https://img.shields.io/badge/-WebSockets-2b2b2b?style=flat-square)

Wi-Fi surveillance car built on an ESP32-CAM: live video, driving controls, pan/tilt camera mount and headlight, all in a browser.

<p align="center">
  <img src="https://raw.githubusercontent.com/mubinzz/Muhammod-Mubin/main/projects/cc1.jpeg" width="32%" alt="photo">
  <img src="https://raw.githubusercontent.com/mubinzz/Muhammod-Mubin/main/projects/cc2.jpeg" width="32%" alt="photo">
  <img src="https://raw.githubusercontent.com/mubinzz/Muhammod-Mubin/main/projects/cc3.jpeg" width="32%" alt="photo">
</p>

![Wiring diagram](Camera%20Car%20With%20PanTilt%20Control.png)

## Features
- Live camera stream in the browser
- Drive controls over WebSocket (async web server)
- Pan/tilt camera servos (GPIO 14 / 15)
- Dimmable LED headlight (GPIO 4)

## Hardware
| Part | Details |
|---|---|
| Controller | AI-Thinker ESP32-CAM |
| Motor driver | L298N / dual H-bridge |
| Servos | 2× SG90 for pan/tilt |

## Repository layout
| File | Purpose |
|---|---|
| `Camera_Car_with_PanTilt_Control.ino` | Camera, web server, motor & servo control |
| `Camera Car With PanTilt Control.png` | Wiring diagram |

## Build & upload
1. Open the `.ino` file in the Arduino IDE (or PlatformIO).
2. Install the board package for your controller and these libraries: **ESPAsyncWebServer**, **AsyncTCP**, **ESP32Servo**.
3. Check the pin definitions at the top of the sketch against your wiring.
4. Select the board and port, then upload.

---
Built by [Muhammod Mubin](https://github.com/mubinzz) · Mechatronics Engineering, KUET
