# Wi-Fi RC Car (ESP32 + 3D-Printed Chassis)

A 3D-printed RC buggy that you drive from a phone or tablet. The ESP32 creates its own Wi-Fi network and serves a web page with two touch joysticks, one for throttle and one for steering. No app or router needed. I designed every printed part in Fusion 360 and wrote the firmware.

<p align="center">
  <img src="rccarimages/car-with-controller.jpg" alt="The car next to a tablet showing the two-joystick control page" width="420">
  <img src="rccarimages/car-side.jpg" alt="Side view of the car showing the ESP32 board, spur-gear drive and buck converter" width="300">
</p>

<p align="center">
  <img src="rccarimages/rc-car-demo.gif" alt="Driving the car from a tablet" width="420">
</p>

<!-- Full demo video: drag rc-car-demo.mp4 into this README in the GitHub editor and it embeds as a player -->

## How it works
1. The ESP32 starts a Wi-Fi access point (`Nathaly_Buggy`).
2. Connect a phone or tablet to it and open the IP printed on the serial monitor (usually `192.168.4.1`).
3. The page shows two joysticks:
   - **Left joystick (drive):** forward and back, mapped to motor speed −255 to 255
   - **Right joystick (steer):** left and right, mapped to a servo angle of 75–105° (90° is straight)
4. Releasing a joystick stops the motor or re-centers the steering. A **STOP** button cuts the motor and straightens the wheels.

The browser sends simple HTTP requests (`/motor?speed=`, `/steer?angle=`, `/stop`), and the ESP32 parses them and updates the outputs.

## Hardware
| Part | Details |
|---|---|
| Microcontroller | ESP32 dev board soldered onto a perfboard (Wi-Fi soft AP + web server) |
| Drive motor driver | TB6612FNG (PWMA = GPIO 25, AIN1 = 26, AIN2 = 27, STBY = 14), 1 kHz 8-bit PWM |
| Drivetrain | DC gear motor driving the rear axle through a 3D-printed spur-gear pair <!-- TODO: motor model and gear ratio --> |
| Steering | Servo on GPIO 18 with a printed linkage to the front wheels, limited to ±15° to protect the linkage |
| Power | LiPo battery (XT60 connector) with an on/off switch, and a buck converter with a voltage display that steps it down for the ESP32 and servo <!-- TODO: battery cell count / voltage --> |
| Chassis | 3D printed in <!-- TODO: PLA/PETG -->, multi-level layout with the electronics deck on top. Designed in Fusion 360 |

## Mechanical design
<!-- TODO: 2–4 sentences on the design: how the steering linkage works, how the motor and electronics mount, anything you redesigned after a first print (e.g. tolerances, snap fits, wheel hubs) -->

| File | Part |
|---|---|
| `cad/rc-carstls/chassis.stl` | Main chassis |
| `cad/rc-carstls/circuitholder.stl` | Electronics deck |
| `cad/rc-carstls/gear 1.stl`, `cad/rc-carstls/gear2.stl` | Spur-gear pair for the rear drive |
| `cad/rc-carstls/rearwheel.stl`, `cad/rc-carstls/Frontwheel.stl`, `cad/rc-carstls/wheel_outer.stl` | Wheels and tire |
| `cad/rc-carstls/shaft2onesidefinal.stl`, `cad/rc-carstls/shaftothersidefinal.stl` | Rear axle shafts |
| `cad/rc-carstls/frontwheelshaft.stl`, `cad/rc-carstls/frontshaftwheelfinal.stl` | Front wheel shafts |
| `cad/rc-carstls/basepivot.stl`, `cad/rc-carstls/Lpivotnew.stl`, `cad/rc-carstls/pivotshaft*.stl`, `cad/rc-carstls/linktoservo.stl` | Steering linkage (servo link, L-pivots, pivot shafts) |
| `cad/rc-carstls/biggerbelt.stl`, `cad/rc-carstls/smallbelt2.stl` | <!-- TODO: what these are --> |

## Code
`arduinocode/car_toy_joystick.ino`: Arduino sketch for the ESP32 (libraries: `WiFi`, `ESP32Servo`).

Before uploading the code, change the Wi-Fi password in the sketch:
```cpp
const char* password = "CHANGE_ME";  // at least 8 characters
```

## What I'd improve next
<!-- TODO: e.g. WebSockets instead of HTTP requests for lower latency, ultrasonic sensors for obstacle avoidance, closed-loop speed control. This links nicely to your autonomous RC car project idea. -->

## Tools
Fusion 360, 3D printing, ESP32 (Arduino), C++, HTML/JavaScript
