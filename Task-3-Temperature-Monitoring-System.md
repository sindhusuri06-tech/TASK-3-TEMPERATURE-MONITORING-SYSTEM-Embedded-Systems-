# TASK 3: Temperature Monitoring System

## Objective
To design a temperature monitoring system using a temperature sensor and display the readings.

## Components Required
- Arduino Uno
- Temperature Sensor (LM35)
- LCD / Serial Monitor
- Jumper Wires
- Breadboard

## Working Principle
The LM35 temperature sensor measures temperature and sends analog data to the Arduino. The Arduino converts it into temperature values and displays it on the serial monitor or LCD.

## Circuit Description
- LM35 VCC → 5V
- LM35 GND → GND
- LM35 Output → A0 pin of Arduino

## Arduino Code
```cpp
int tempPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(tempPin);
  float voltage = sensorValue * (5.0 / 1023.0);
  float temperature = voltage * 100;

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.println(" °C");

  delay(1000);
}
