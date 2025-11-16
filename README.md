<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bluetooth RC Car</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0c0c0c;
  color: #fff;
  line-height: 1.6;
}
h2 {
  text-align: center;
  margin-top: 40px;
  font-size: 32px;
  text-transform: uppercase;
}
section {
  padding: 40px 20px;
}
header {
  background: linear-gradient(45deg, #0ff, #09f);
  padding: 25px;
  text-align: center;
  font-size: 36px;
  font-weight: bold;
  color: #000;
  letter-spacing: 2px;
  text-shadow: 0 0 5px #fff;
}
nav {
  display: flex;
  justify-content: center;
  background: #111;
  padding: 12px;
}
nav a {
  color: #0ff;
  margin: 0 15px;
  text-decoration: none;
  font-size: 20px;
}
nav a:hover {
  color: #fff;
}
.hero {
  text-align: center;
  padding: 50px 20px;
}
.hero img {
  width: 80%;
  max-width: 500px;
  border-radius: 20px;
  box-shadow: 0 0 25px cyan;
  animation: glow 2s infinite alternate;
}
@keyframes glow {
  from { box-shadow: 0 0 10px cyan; }
  to   { box-shadow: 0 0 30px cyan; }
}
.card-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 25px;
  margin-top: 30px;
}
.card {
  background: #111;
  width: 300px;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 0 15px #0ff4;
  text-align: center;
}
.card img {
  width: 100%;
  border-radius: 10px;
}
.controls {
  text-align: center;
  margin-top: 40px;
}
button.control {
  width: 150px;
  height: 70px;
  margin: 10px;
  font-size: 22px;
  border-radius: 12px;
  border: none;
  background: #28a745;
  color: white;
  cursor: pointer;
  transition: 0.2s;
}
button.control:active {
  transform: scale(0.96);
  background: #3cd75f;
}
#connectBtn {
  padding: 18px 40px;
  font-size: 24px;
  border-radius: 12px;
  border: none;
  background: #007bff;
  color: white;
  cursor: pointer;
  margin-bottom: 20px;
}
.gallery {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}
.gallery img {
  width: 280px;
  border-radius: 12px;
  transition: 0.3s;
  box-shadow: 0 0 15px #0ff3;
}
.gallery img:hover {
  transform: scale(1.1);
  box-shadow: 0 0 25px #0ff;
}
</style>
</head>
<body>
<header>Bluetooth RC Car</header>
<nav>
  <a href="#about">About</a>
  <a href="#working">How It Works</a>
  <a href="#wiring">Wiring</a>
  <a href="#code">Arduino Code</a>
  <a href="#gallery">Photos</a>
  <a href="#controller">Controller</a>
</nav>
<!-- ---------- HERO ---------- -->
<section class="hero">
  <h2>Bluetooth RC Car Project</h2>
  <img src="images/phonecontrol.jpg" alt="Smartphone controlling car">
  <p style="max-width:700px;margin:auto;margin-top:20px;">
    This interactive project lets you build and control a 4-wheel Bluetooth-enabled robotic car using
    Arduino, L298N motor driver, HC-05 module, and your smartphone or laptop.
  </p>
</section>
<!-- ---------- ABOUT ---------- -->
<section id="about">
  <h2>About the Project</h2>
  <div class="card-container">
    <div class="card">
      <img src="images/arduino.jpg" alt="Arduino UNO">
      <h3>Arduino UNO</h3>
      <p>The brain of the car controlling all motors and Bluetooth communication.</p>
    </div>
    <div class="card">
      <img src="images/motor_driver_shield.jpg" alt="Motor Driver Shield">
      <h3>L298N Motor Driver Shield</h3>
      <p>Controls all 4 motors with independent direction and speed control.</p>
    </div>
    <div class="card">
      <img src="images/hc05.jpg" alt="HC-05 Bluetooth Module">
      <h3>HC-05 Bluetooth</h3>
      <p>Enables wireless communication between your device and the robot.</p>
    </div>
  </div>
</section>
<!-- ---------- HOW IT WORKS ---------- -->
<section id="working">
  <h2>How the Car Works</h2>
  <img src="images/wiring_diagram.jpg" alt="Bluetooth car wiring diagram" style="display:block;width:90%;max-width:650px;margin:20px auto;box-shadow:0px 0px 18px cyan; border-radius:10px">
  <p style="max-width:900px;margin:auto;">
    The Bluetooth-controlled car uses an HC-05 Bluetooth module paired to a smartphone or laptop.
    When the user presses a button on the interactive control interface, the command is sent through
    Bluetooth to the Arduino Uno.  
    <br><br>
    The Arduino receives a character such as:
  </p>
  <ul style="max-width:700px;margin:auto;font-size:20px;">
    <li><b>'F'</b> → Move Forward</li>
    <li><b>'B'</b> → Move Backward</li>
    <li><b>'L'</b> → Turn Left</li>
    <li><b>'R'</b> → Turn Right</li>
    <li><b>'S'</b> → Stop</li>
  </ul>
  <p style="max-width:900px;margin:auto;">
    Based on this command, the Arduino activates the L298N motor driver, which powers and controls
    all four DC gear motors.
  </p>
</section>
<!-- ---------- WIRING ---------- -->
<section id="wiring">
  <h2>Wiring Diagram and Components</h2>
  <div class="gallery">
    <img src="images/wiring_diagram.jpg" alt="Car Wiring Diagram">
    <img src="images/battery.jpg" alt="18650 batteries for the project">
    <img src="images/batteryholder.jpg" alt="Battery holder">
    <img src="images/jumperwires.jpg" alt="Female to female jumper wires">
    <img src="images/motorgearbox.jpg" alt="TT Gear Motor">
  </div>
  <p style="max-width:800px;margin:auto;margin-top:15px;">
    The wiring uses a simple configuration:  
    Left motors → OUT1/OUT2, Right motors → OUT3/OUT4 on L298N.  
    HC-05 TX → Arduino D2 and RX → D3 using a voltage divider.
  </p>
</section>
<!-- ---------- ARDUINO CODE ---------- -->
<section id="code">
  <h2>Arduino Code</h2>
  <pre style="background:#111;padding:20px;border-radius:10px;overflow:auto;max-width:900px;margin:auto;">
#include &lt;SoftwareSerial.h&gt;
SoftwareSerial BT(2, 3);

int IN1 = 8, IN2 = 9, IN3 = 10, IN4 = 11;
int ENA = 5, ENB = 6;

void setup(){
  BT.begin(9600);
  pinMode(IN1,OUT); pinMode(IN2,OUT);
  pinMode(IN3,OUT); pinMode(IN4,OUT);
  pinMode(ENA,OUT); pinMode(ENB,OUT);
  analogWrite(ENA,200);
  analogWrite(ENB,200);
}

void loop(){
  if(BT.available()){
    char c = BT.read();
    if(c=='F') forward();
    else if(c=='B') backward();
    else if(c=='L') left();
    else if(c=='R') right();
    else stopCar();
  }
}
  </pre>
</section>
<!-- ---------- GALLERY ---------- -->
<section id="gallery">
  <h2>Project Photos</h2>
  <div class="gallery">
    <img src="images/arduino.jpg" alt="Arduino UNO">
    <img src="images/hc05.jpg" alt="HC-05 Bluetooth Module">
    <img src="images/motor_driver_shield.jpg" alt="L298N Motor Driver Shield">
    <img src="images/battery.jpg" alt="18650 Battery">
    <img src="images/batteryholder.jpg" alt="Battery Holder">
    <img src="images/jumperwires.jpg" alt="Jumper Wires">
    <img src="images/motorgearbox.jpg" alt="TT Gear Motor">
    <img src="images/phonecontrol.jpg" alt="Controlling Car with Smartphone">
  </div>
</section>
<!-- ---------- BLUETOOTH CONTROLLER ---------- -->
<section id="controller">
  <h2>Interactive Bluetooth Controller</h2>
  <button id="connectBtn">🔵 Connect Bluetooth</button>
  <div class="controls">
    <div><button class="control" onclick="send('F')">⬆ Forward</button></div>
    <button class="control" onclick="send('L')">⬅ Left</button>
    <button class="control" onclick="send('S')">⛔ Stop</button>
    <button class="control" onclick="send('R')">➡ Right</button>
    <div><button class="control" onclick="send('B')">⬇ Backward</button></div>
  </div>
</section>
<script>
let device, txCharacteristic;

async function connectBluetooth() {
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ services: ["6e400001-b5a3-f393-e0a9-e50e24dcca9e"] }]
    });

    const server = await device.gatt.connect();
    const service = await server.getPrimaryService("6e400001-b5a3-f393-e0a9-e50e24dcca9e");

    txCharacteristic = await service.getCharacteristic("6e400002-b5a3-f393-e0a9-e50e24dcca9e");

    alert("Connected to your car!");
  } catch (err) {
    alert("Connection failed: " + err);
  }
}

async function send(cmd) {
  if (!txCharacteristic) return alert("Connect first!");
  await txCharacteristic.writeValue(new TextEncoder().encode(cmd));
}

document.getElementById("connectBtn").onclick = connectBluetooth;
</script>
</body>
</html>
