# Innovation-Lab
# Smart Rainwater Harvesting System

## Project Overview
The Smart Rainwater Harvesting System is an IoT-based project designed to collect, manage and utilize rainwater efficiently.

The system uses an ESP32 microcontroller and a motor to support automated water management.

## Objectives
- Promote rainwater conservation.
- Reduce water wastage.
- Implement smart water management.
- Develop a cost-effective automated system.

## Hardware Requirements
- ESP32 Development Board
- Water Level Sensor (if used in your design)
- DC Motor / Water Pump
- Motor Driver or Relay Module
- Connecting Wires
- Power Supply
- Water Storage Tank

## Software Requirements
- Arduino IDE
- ESP32 Board Package
- Embedded C / Arduino Programming

## Project Structure
- code/
- #define SENSOR_PIN 34
#define RELAY_CONTROL_PIN 27

const int WATER_LOW = 1900;
const int BUZZER_THRESHOLD = 2100;
const int WATER_HIGH = 2200;

bool motorRunning = false;

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);

  digitalWrite(RELAY_CONTROL_PIN, LOW);
  pinMode(RELAY_CONTROL_PIN, OUTPUT);
}

void loop() {
  long total = 0;

  for (int i = 0; i < 10; i++) {
    total += analogRead(SENSOR_PIN);
    delay(10);
  }

  int reading = total / 10;

  Serial.print("Water reading: ");
  Serial.println(reading);

  if (!motorRunning && reading >= WATER_HIGH) {
    motorRunning = true;
    digitalWrite(RELAY_CONTROL_PIN, HIGH);
    Serial.println("MOTOR ON");
  }
  else if (motorRunning && reading <= WATER_LOW) {
    motorRunning = false;
    digitalWrite(RELAY_CONTROL_PIN, LOW);
    Serial.println("MOTOR OFF");
  }

  if (reading >= BUZZER_THRESHOLD &&
      reading < WATER_HIGH) {
    Serial.println("WARNING: BUZZER ALERT!");
  }

  delay(500);
}
- circuit-diagram/ Circuit Diagram 
- documentation/ - Project report and presentation

## Applications
- Homes and residential buildings
- Educational institutions
- Water conservation systems
- Sustainable water management

## Developed By
Saurash
Khushi Singh
Shivam Vashishtha
Vedant Tripathi
Devkinandan Pandey
Sakshi
