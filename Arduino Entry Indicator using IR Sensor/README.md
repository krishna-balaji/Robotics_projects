# 💡 Arduino IR Sensor + External LED

A simple Arduino project where an **IR obstacle sensor** detects a nearby object and turns **ON an external LED** connected on a breadboard.  
When no object is detected, the LED turns **OFF**.

This project is ideal for **beginners**, **school/college mini-projects**, and learning basic **digital input/output** with Arduino.

---

## 📌 Features
- IR-based object detection
- External LED indication on breadboard
- Simple wiring and clean logic
- Tested with Arduino UNO

---

## 🛠️ Components Required
- Arduino UNO (or compatible)
- IR Obstacle Sensor (3-pin)
- LED (any color)
- 220Ω resistor
- Breadboard
- Jumper wires
- USB cable

---

## 🔌 Wiring Connections

### **IR Sensor → Arduino**
| IR Sensor Pin | Arduino Pin |
|---------------|-------------|
| VCC | 5V |
| GND | GND |
| OUT | D9 |

### **LED → Arduino**
| LED Connection | Arduino Pin |
|----------------|-------------|
| LED long leg (+) | D8 (via 220Ω resistor) |
| LED short leg (–) | GND |

---
### **LED Wiring**
* Arduino Pin 8 → 220Ω resistor → LED (+)
* LED (–) → GND

---

``` cpp



## 🧾 Arduino Code

```cpp
const int IR_SENSOR_PIN = 9;
const int LED_PIN = 8;   // External LED

void setup() {
  Serial.begin(9600);
  pinMode(IR_SENSOR_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  int sensorState = digitalRead(IR_SENSOR_PIN);

  if (sensorState == LOW) {        // Object detected
    digitalWrite(LED_PIN, HIGH);
    Serial.println("Object detected!");
  } 
  else {
    digitalWrite(LED_PIN, LOW);
    Serial.println("No object.");
  }

  delay(100);
}
```
## ▶️ How It Works

- The IR sensor continuously monitors for nearby objects
- When an object is detected, the sensor output changes
- Arduino reads the sensor signal and turns the LED **ON**
- When the object moves away, the LED turns **OFF**

---

## ▶️ How to Run

1. Open **Arduino IDE**
2. Select **Tools → Board → Arduino UNO**
3. Select the correct **COM Port**
4. Upload the code to the Arduino
5. Move your hand near the IR sensor — the LED will glow


