# Kitchen-safety-360
 ESP32-based SG90 servo motor control using PWM signals. Automatically rotates the servo between 0°, 90°, and 180° at one-second intervals, with continuous operation and Serial Monitor output.
#include <ESP32Servo.h>

Servo myServo;

#define SERVO_PIN 18

void setup()
{
  Serial.begin(115200);

  myServo.setPeriodHertz(50);
  myServo.attach(SERVO_PIN, 500, 2400);

  Serial.println("SG90 SERVO MOTOR STARTED");
}

void loop()
{
  myServo.write(0);
  Serial.println("Servo Angle: 0");
  delay(1000);

  myServo.write(90);
  Serial.println("Servo Angle: 90");
  delay(1000);

  myServo.write(180);
  Serial.println("Servo Angle: 180");
  delay(1000);
}
