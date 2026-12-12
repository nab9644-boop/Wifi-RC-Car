#include <WiFi.h>
#include <ESP32Servo.h>

const char* ssid = "Nathaly_Buggy";
const char* password = "CHANGE_ME";

WiFiServer server(80);

// Servo
Servo steeringServo;
const int servoPin = 18;

// Motor driver TB6612
const int PWMA = 25;
const int AIN1 = 26;
const int AIN2 = 27;
const int STBY = 14;

// Values
int centerAngle = 90;
int motorSpeed = 0;

void setMotor(int speedVal) {
  speedVal = constrain(speedVal, -255, 255);

  if (speedVal > 0) {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
    ledcWrite(PWMA, speedVal);
  } 
  else if (speedVal < 0) {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
    ledcWrite(PWMA, -speedVal);
  } 
  else {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
    ledcWrite(PWMA, 0);
  }
}

void setup() {
  Serial.begin(115200);

  steeringServo.attach(servoPin);
  steeringServo.write(centerAngle);

  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(STBY, OUTPUT);
  digitalWrite(STBY, HIGH);

  ledcAttach(PWMA, 1000, 8);

  WiFi.softAP(ssid, password);
  server.begin();

  Serial.println("Connect to WiFi: Nathaly_Buggy");
  Serial.print("Open: ");
  Serial.println(WiFi.softAPIP());
}

String page() {
  return R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body {
    font-family: Arial;
    text-align: center;
    background: #111;
    color: white;
    margin: 0;
  }

  h1 {
    margin-top: 20px;
  }

  .container {
    display: flex;
    justify-content: space-around;
    align-items: center;
    height: 70vh;
  }

  .joystick {
    width: 180px;
    height: 180px;
    background: #333;
    border-radius: 50%;
    position: relative;
    touch-action: none;
  }

  .knob {
    width: 70px;
    height: 70px;
    background: #00aaff;
    border-radius: 50%;
    position: absolute;
    left: 55px;
    top: 55px;
  }

  button {
    font-size: 24px;
    padding: 15px 35px;
    border-radius: 12px;
    border: none;
    background: red;
    color: white;
  }

  p {
    font-size: 18px;
  }
</style>
</head>
<body>

<h1>Nathaly Buggy Control</h1>

<div class="container">
  <div>
    <p>Drive</p>
    <div class="joystick" id="driveJoy">
      <div class="knob" id="driveKnob"></div>
    </div>
  </div>

  <div>
    <p>Steering</p>
    <div class="joystick" id="steerJoy">
      <div class="knob" id="steerKnob"></div>
    </div>
  </div>
</div>

<button onclick="send('/stop')">STOP</button>

<script>
function send(path) {
  fetch(path).catch(err => console.log(err));
}

function setupJoystick(joyId, knobId, type) {
  const joy = document.getElementById(joyId);
  const knob = document.getElementById(knobId);

  let center = 90;
  let maxMove = 55;

  function moveKnob(x, y) {
    knob.style.left = (55 + x) + "px";
    knob.style.top = (55 + y) + "px";
  }

  function resetKnob() {
    moveKnob(0, 0);
    if (type === "drive") send("/motor?speed=0");
    if (type === "steer") send("/steer?angle=90");
  }

  joy.addEventListener("touchmove", function(e) {
    e.preventDefault();

    const rect = joy.getBoundingClientRect();
    const touch = e.touches[0];

    let x = touch.clientX - rect.left - center;
    let y = touch.clientY - rect.top - center;

    x = Math.max(-maxMove, Math.min(maxMove, x));
    y = Math.max(-maxMove, Math.min(maxMove, y));

    if (type === "drive") {
      moveKnob(0, y);
      let speed = Math.round((-y / maxMove) * 255);
      send("/motor?speed=" + speed);
    }

    if (type === "steer") {
      moveKnob(x, 0);
      let angle = Math.round(90 + (x / maxMove) * 20);
      send("/steer?angle=" + angle);
    }
  });

  joy.addEventListener("touchend", function(e) {
    resetKnob();
  });
}

setupJoystick("driveJoy", "driveKnob", "drive");
setupJoystick("steerJoy", "steerKnob", "steer");
</script>

</body>
</html>
)rawliteral";
}

void loop() {
  WiFiClient client = server.available();

  if (client) {
    String request = client.readStringUntil('\r');
    client.flush();

    if (request.indexOf("GET /motor?speed=") >= 0) {
      int index = request.indexOf("speed=") + 6;
      int speedVal = request.substring(index).toInt();
      setMotor(speedVal);
    }

    else if (request.indexOf("GET /steer?angle=") >= 0) {
      int index = request.indexOf("angle=") + 6;
      int angleVal = request.substring(index).toInt();
      angleVal = constrain(angleVal, 75, 105);
      steeringServo.write(angleVal);
    }

    else if (request.indexOf("GET /stop") >= 0) {
      setMotor(0);
      steeringServo.write(90);
    }

    client.println("HTTP/1.1 200 OK");
    client.println("Content-type:text/html");
    client.println("Connection: close");
    client.println();
    client.println(page());
    client.stop();
  }
}
