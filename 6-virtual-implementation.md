# virtual implementation of rope walking bot 
## 2D sketch 
![WhatsApp Image 2025-06-17 at 18 12 51_1179eee4](https://github.com/user-attachments/assets/ca7801ab-16d5-482b-a6be-1799a084b8de)

## 3D model of all parts 
![Screenshot (197)](https://github.com/user-attachments/assets/33c17696-d4ef-4817-a9ea-fef70e2c2948)
![Screenshot (198)](https://github.com/user-attachments/assets/3e807948-1fb9-4105-9db0-341b5e02a18e)
![Screenshot (199)](https://github.com/user-attachments/assets/fdf19815-35ab-4bc7-a392-a8ad7e579e09)
![Screenshot (201)](https://github.com/user-attachments/assets/0d8b8fbb-2da2-4f3e-bc24-e53f18e54afd)
![Screenshot (205)](https://github.com/user-attachments/assets/689396a6-97bc-4ccd-ba47-dfe4055114f2)
![Screenshot (207)](https://github.com/user-attachments/assets/60c7d7c8-e83d-455f-a7df-8b2c4235ac61)
![Screenshot (208)](https://github.com/user-attachments/assets/089a6951-4f2f-462d-9a76-9ffcc71251c5)
## 3D model assembly
![Screenshot (200)](https://github.com/user-attachments/assets/5577b854-5d9f-4372-b7ae-6591b8a7524d)
![Screenshot (202)](https://github.com/user-attachments/assets/12471fb8-0f07-4d7d-ac53-e2bf781bf302)
![Screenshot (203)](https://github.com/user-attachments/assets/09a9b840-5fec-4a58-aa72-6096a62d44cb)
## circuit diagram
![WhatsApp Image 2025-06-17 at 16 00 19_a8fa6b4d](https://github.com/user-attachments/assets/bab307c9-6b67-4639-9674-06e36dda481f)

## motor calculations
![WhatsApp Image 2025-06-18 at 16 29 40_8e45ca5e](https://github.com/user-attachments/assets/14fde530-d9f5-4545-9ab8-ed802e23822c)
![Screenshot (239)](https://github.com/user-attachments/assets/624c6172-de35-456e-aafd-50ddb172f8d5)
![Screenshot (240)](https://github.com/user-attachments/assets/662bb4c7-7902-49a4-adee-82e254b1ab88)

Step 1: Calculate Weight Force
Formula: F = m × g
Given: m = 1.043 kg, g = 9.81 m/s²
Calculation: F = 1.043 × 9.81 = 10.229 N

Step 2: Torque Required to Move the Bot
Formula: Torque = F × r
Given: r = 0.02 m (2 cm pulley radius)
Calculation: Torque = 10.229 × 0.02 = 0.2046 Nm
Required Torque ≈ 0.205 Nm

Step 3: Speed with 60 RPM Motor
Pulley Circumference: C = 2 × π × r = 2 × 3.1416 × 0.02 = 0.1256 m
Distance moved per minute: 60 × 0.1256 = 7.536 m/min
Speed: 7.536 ÷ 60 = 0.1256 m/s = 12.56 cm/s

Step 4: Required RPM to Move at 5 cm/s
Formula: RPM = (Speed × 60) ÷ (2 × π × r)
Calculation: RPM = (0.05 × 60) ÷ (2 × 3.1416 × 0.02) ≈ 3 ÷ 0.1256 ≈ 23.87 RPM

Step 5: Suitability of 60 RPM Motor

Required Torque: ~0.205 Nm

Johnson 60 RPM motor provides ~0.3–0.5 Nm → Sufficient

Speed at 60 RPM: 12.56 cm/s → Higher than required (5 cm/s)

Can reduce speed via PWM control or software

Conclusion:
The 60 RPM motor is suitable in terms of torque and can be used effectively. Use PWM or code-based speed control to regulate its motion for precision.

## Flow Chart
![ChatGPT Image Jun 18, 2025, 05_07_37 PM](https://github.com/user-attachments/assets/77a18484-7c3c-4064-955d-8493d0a9a773)

## bill of materials 

Sl. No | Sprint No | Date | Part Name / Drawing | Name of the Consumables | Specification | Qty | Student Sign | Guide Sign | Store Incharge Sign
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 1 | - | Project (Lymphatic Pump) | Acrylic sheet | 105 × 135 | 01 | ✓ | ✓ | ✓
2 | 1 | - | Project | Acrylic sheet | 85 × 85 | 02 | ✓ | ✓ | ✓
3 | 1 | - | Project | Acrylic sheet | 85 × 135 | 01 | ✓ | ✓ | ✓
4 | 1 | - | Project | M3×30 bolt | - | 04 | ✓ | ✓ | ✓
5 | 2 | - | Frame Box | Fevikwik | - | 01 | ✓ | ✓ | ✓
6 | 2 | - | Frame Box | Upper Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
7 | 2 | - | Frame Box | Squid Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
8 | 3 | - | Rod | Nylon Pipe | 8 mm Ø | 01 | ✓ | ✓ | ✓
9 | 3 | - | Rod | Squid Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
10 | 3 | - | Rod | Nylon Pipe | 6 mm Ø | 01 | ✓ | ✓ | ✓
11 | 3 | - | Rod | Acrylic Pipe | 8 mm Ø | 01 | ✓ | ✓ | ✓
12 | 4 | - | Rod | Squid Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
13 | 4 | - | Rod | Steel Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
14 | 4 | - | Rod | Steel Rod | 6 mm Ø | 01 | ✓ | ✓ | ✓
15 | 4 | - | Rod | Acrylic Pipe | 6 mm Ø | 01 | ✓ | ✓ | ✓
16 | 5 | - | Clamp | Nut | M3 | 02 | ✓ | ✓ | ✓
17 | 5 | - | Clamp | Clamp | U | 01 | ✓ | ✓ | ✓
18 | 5 | - | Clamp | Clamp | D | 01 | ✓ | ✓ | ✓
19 | 6 | - | - | Clamp | U | 01 | ✓ | ✓ | ✓
20 | 6 | - | - | Clamp | D | 01 | ✓ | ✓ | ✓







 
## DOIT Esp32 DevKit code with Web Controls

```cpp
#include <WiFi.h>
#include <WebServer.h>

// WiFi credentials
const char* ssid = "YourWiFiSSID";     // Replace with your WiFi SSID
const char* password = "YourWiFiPassword"; // Replace with your WiFi password

// Pin definitions
#define RELAY_IN1 18  // Relay IN1 connected to D18
#define RELAY_IN2 13  // Relay IN2 connected to D13
#define IR_SENSOR 5   // IR sensor OUT connected to D5

// Web server on port 80
WebServer server(80);

// Motor states
enum MotorState { STOP, FORWARD, BACKWARD };
MotorState motorState = STOP;

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("Starting ESP32...");

  pinMode(RELAY_IN1, OUTPUT);
  pinMode(RELAY_IN2, OUTPUT);
  pinMode(IR_SENSOR, INPUT);

  digitalWrite(RELAY_IN1, HIGH);
  digitalWrite(RELAY_IN2, HIGH);

  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);

  unsigned long startAttemptTime = millis();
  const unsigned long timeout = 10000;

  while (WiFi.status() != WL_CONNECTED && millis() - startAttemptTime < timeout) {
    delay(500);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nConnected to WiFi");
    Serial.print("IP Address: ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\nFailed to connect to WiFi. Check SSID, password, or signal strength.");
    return;
  }

  server.on("/", handleRoot);
  server.on("/forward", handleForward);
  server.on("/backward", handleBackward);
  server.on("/stop", handleStop);

  server.begin();
  Serial.println("Web server started");
}

void loop() {
  if (WiFi.status() == WL_CONNECTED) {
    server.handleClient();
  } else {
    Serial.println("WiFi disconnected. Attempting to reconnect...");
    WiFi.reconnect();
    delay(5000);
  }

  if (digitalRead(IR_SENSOR) == LOW) {
    stopMotor();
    Serial.println("Obstacle detected, motor paused");
  } else {
    switch (motorState) {
      case FORWARD:
        forwardMotor();
        Serial.println("No obstacle, resuming Forward");
        break;
      case BACKWARD:
        backwardMotor();
        Serial.println("No obstacle, resuming Backward");
        break;
      case STOP:
        stopMotor();
        break;
    }
  }
  delay(100);
}

void handleRoot() {
  String html = "<html><body><h1>Rope Walking Bot Control</h1>";
  html += "<p><a href=\"/forward\"><button style=\"font-size:20px; padding:10px; margin:5px;\">Forward</button></a></p>";
  html += "<p><a href=\"/backward\"><button style=\"font-size:20px; padding:10px; margin:5px;\">Backward</button></a></p>";
  html += "<p><a href=\"/stop\"><button style=\"font-size:20px; padding:10px; margin:5px;\">Stop</button></a></p>";
  html += "<p>Motor State: " + String(motorState == FORWARD ? "Forward (Anticlockwise)" : motorState == BACKWARD ? "Backward (Clockwise)" : "Stopped") + "</p>";
  html += "</body></html>";
  server.send(200, "text/html", html);
}

void handleForward() {
  if (digitalRead(IR_SENSOR) == HIGH) {
    motorState = FORWARD;
    forwardMotor();
    Serial.println("Forward button pressed (should be anticlockwise)");
  } else {
    Serial.println("Obstacle detected, cannot start forward");
  }
  server.sendHeader("Location", "/");
  server.send(303);
}

void handleBackward() {
  if (digitalRead(IR_SENSOR) == HIGH) {
    motorState = BACKWARD;
    backwardMotor();
    Serial.println("Backward button pressed (should be clockwise)");
  } else {
    Serial.println("Obstacle detected, cannot start backward");
  }
  server.sendHeader("Location", "/");
  server.send(303);
}

void handleStop() {
  motorState = STOP;
  stopMotor();
  Serial.println("Stop button pressed");
  server.sendHeader("Location", "/");
  server.send(303);
}

void forwardMotor() {
  Serial.println("Forward: IN1 LOW, IN2 HIGH");
  digitalWrite(RELAY_IN1, LOW);
  digitalWrite(RELAY_IN2, HIGH);
}

void backwardMotor() {
  Serial.println("Backward: IN1 HIGH, IN2 LOW");
  digitalWrite(RELAY_IN1, HIGH);
  digitalWrite(RELAY_IN2, LOW);
}

void stopMotor() {
  Serial.println("Stop: IN1 HIGH, IN2 HIGH");
  digitalWrite(RELAY_IN1, HIGH);
  digitalWrite(RELAY_IN2, HIGH);
}


