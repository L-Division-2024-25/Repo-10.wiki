#include <WiFi.h>

#include <WebServer.h>

#include <ESP32Servo.h>

#include <Stepper.h>


// Servo objects for three servos

Servo servo1;

Servo servo2;

Servo servo3;


// Define pin numbers for each servo

const int servoPin1 = 5;

const int servoPin2 = 18;

const int servoPin3 = 19;


// Stepper motor parameters

const int stepsPerRevolution = 200;

Stepper stepper1(stepsPerRevolution, 32, 33, 25, 26); // First stepper motor pins

Stepper stepper2(stepsPerRevolution, 27, 14, 12, 13); // Second stepper motor pins (vertical movement)


// Wi-Fi credentials

const char* ssid = "GalaxyA";

const char* password = "filt1780";


// Web server

WebServer server(80);


// Initial angles for servos

int angle1 = 90;

int angle2 = 90;

int angle3 = 90;


// Function to move servos

void moveServo1(int angle) {

  angle1 = constrain(angle, 0, 180);

  servo1.write(angle1);

}


void moveServo2(int angle) {

  angle2 = constrain(angle, 0, 180);

  servo2.write(angle2);

}


void moveServo3(int angle) {

  angle3 = constrain(angle, 0, 180);

  servo3.write(angle3);

}


void rotateAllServos(int angle) {

  angle1 = constrain(angle1 + angle, 0, 180);

  angle2 = constrain(angle2 + angle, 0, 180);

  angle3 = constrain(angle3 + angle, 0, 180);

  servo1.write(angle1);

  servo2.write(angle2);

  servo3.write(angle3);

}


// Function to lift up

void liftUp() {

  stepper1.setSpeed(60);

  stepper2.setSpeed(60);

  stepper1.step(200);

  stepper2.step(200);

  server.send(200, "text/html", "Lifting up.");

}


// Function to lift down

void liftDown() {

  stepper1.setSpeed(60);

  stepper2.setSpeed(60);

  stepper1.step(-200);

  stepper2.step(-200);

  server.send(200, "text/html", "Lifting down.");

}


// HTML page with buttons

void handleRoot() {

  String page = R"rawliteral(

    <!DOCTYPE html>

    <html>

    <head>

      <title>Monitor Gimbal Control</title>

      <style>

        body {

          font-family: Arial, sans-serif;

          background-color: #f0f0f5;

          text-align: center;

        }

        h1 {

          color: #333;

        }

        button {

          background-color: #4CAF50;

          color: white;

          padding: 15px 30px;

          margin: 10px;

          border: none;

          border-radius: 8px;

          font-size: 18px;

          cursor: pointer;

        }

        button:hover {

          background-color: #45a049;

        }

      </style>

    </head>

    <body>

      <h1>Monitor Gimbal Control</h1>

      <!-- Servo Buttons -->

      <button onclick="sendCommand('/servo1/left')">Servo 1 Left</button>

      <button onclick="sendCommand('/servo1/right')">Servo 1 Right</button><br>

      <button onclick="sendCommand('/servo2/left')">Servo 2 Left</button>

      <button onclick="sendCommand('/servo2/right')">Servo 2 Right</button><br>

      <button onclick="sendCommand('/servo3/left')">Servo 3 Left</button>

      <button onclick="sendCommand('/servo3/right')">Servo 3 Right</button><br>

      <!-- Rotate All Servos -->

      <button onclick="sendCommand('/rotate/left')">Rotate All Left</button>

      <button onclick="sendCommand('/rotate/right')">Rotate All Right</button><br>

      <!-- Stepper Buttons -->

      <button onclick="sendCommand('/lift/up')">Lift Up</button>

      <button onclick="sendCommand('/lift/down')">Lift Down</button>

      <script>

        function sendCommand(command) {

          fetch(command)

            .then(response => response.text())

            .then(data => console.log(data))

            .catch(error => console.error('Error:', error));

        }

      </script>

    </body>

    </html>

  )rawliteral";

  server.send(200, "text/html", page);

}


void setup() {

  Serial.begin(115200);


  // Connect to Wi-Fi

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {

    delay(500);

    Serial.println("Connecting to WiFi...");

  }

  Serial.println("Connected to WiFi");

  Serial.print("IP Address: ");

  Serial.println(WiFi.localIP());


  // Attach the servo motors to their respective pins

  servo1.attach(servoPin1);

  servo2.attach(servoPin2);

  servo3.attach(servoPin3);


  // Set initial positions

  moveServo1(angle1);

  moveServo2(angle2);

  moveServo3(angle3);


  // Start the web server

  server.on("/", handleRoot);

  server.on("/servo1/left", []() { moveServo1(angle1 - 60); server.send(200, "text/html", "Servo 1 moved left"); });

  server.on("/servo1/right", []() { moveServo1(angle1 + 60); server.send(200, "text/html", "Servo 1 moved right"); });

  server.on("/servo2/left", []() { moveServo2(angle2 - 60); server.send(200, "text/html", "Servo 2 moved left"); });

  server.on("/servo2/right", []() { moveServo2(angle2 + 60); server.send(200, "text/html", "Servo 2 moved right"); });

  server.on("/servo3/left", []() { moveServo3(angle3 - 60); server.send(200, "text/html", "Servo 3 moved left"); });

  server.on("/servo3/right", []() { moveServo3(angle3 + 60); server.send(200, "text/html", "Servo 3 moved right"); });

  server.on("/rotate/left", []() { rotateAllServos(-30); server.send(200, "text/html", "Rotated all servos left"); });

  server.on("/rotate/right", []() { rotateAllServos(30); server.send(200, "text/html", "Rotated all servos right"); });

  server.on("/lift/up", liftUp);

  server.on("/lift/down", liftDown);


  server.begin();

  Serial.println("Web server started");

}


void loop() {

  server.handleClient();

}