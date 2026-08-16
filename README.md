#include <Servo.h>

Servo scanner;

const int trigPin = 7;
const int echoPin = 6;
const int servoPin = 5;

const int IN1 = 8;
const int IN2 = 9;
const int IN3 = 10;
const int IN4 = 11;

long getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);

  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH, 30000);

  if (duration == 0)
    return 400;

  long distance = duration * 0.0343 / 2;

  if (distance > 400)
    distance = 400;

  return distance;
}

void moveForward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void stopRobot() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void turnLeft() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);

  delay(450);
  stopRobot();
}

void turnRight() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);

  delay(450);
  stopRobot();
}

long scanAngle(int angle) {

  scanner.write(angle);
  delay(300);

  long distance = getDistance();

  Serial.print(angle);
  Serial.print(",");
  Serial.println(distance);

  return distance;
}

void setup() {

  Serial.begin(9600);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  scanner.attach(servoPin);
  scanner.write(90);

  stopRobot();

  delay(1000);
}

void loop() {

  long leftDistance;
  long frontDistance;
  long rightDistance;

  leftDistance = scanAngle(150);
  frontDistance = scanAngle(90);
  rightDistance = scanAngle(30);

  scanner.write(90);

  if (frontDistance > 30) {

    moveForward();

  } else {

    stopRobot();
    delay(200);

    if (leftDistance > rightDistance &&
        leftDistance > 30) {

      turnLeft();

    } else if (rightDistance > 30) {

      turnRight();

    } else {

      turnRight();
      delay(400);
    }
  }

  delay(100);
}
