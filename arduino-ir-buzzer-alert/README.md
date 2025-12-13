# 🔔 Arduino IR Sensor + Buzzer Alert System

A simple Arduino project where an **IR obstacle sensor** detects motion or proximity, and a **buzzer** activates when an object (e.g., a person) comes near.  
Perfect for **mini-projects, beginners, IoT learners, and DIY security systems**.

---

## 📌 Features
- Detects any nearby object using an IR sensor  
- Buzzer turns **ON** when object detected  
- Buzzer turns **OFF** when no object  
- Simple wiring (only 1 sensor + 1 buzzer)  
- Fully tested on Arduino UNO  

---

## 🛠️ Components Required
- Arduino UNO (or compatible board)  
- IR Obstacle Sensor (3-pin)  
- Active Buzzer (recommended)  
- Jumper wires  
- USB cable  

---

## 🔌 Wiring Diagram

### **IR Sensor → Arduino UNO**
| IR Sensor Pin | Arduino Pin |
|---------------|-------------|
| VCC | 5V |
| GND | GND |
| OUT | D9 |

### **Buzzer → Arduino UNO**
| Buzzer Pin | Arduino Pin |
|------------|-------------|
| + (red) | D7 |
| – (black) | GND |

---


---

## 🧾 Arduino Code

```cpp
const int IR_SENSOR_PIN = 9;  // IR sensor OUT pin
const int BUZZER_PIN = 7;     // Buzzer connected to pin 7

void setup() {
  Serial.begin(9600);

  pinMode(IR_SENSOR_PIN, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  int sensorState = digitalRead(IR_SENSOR_PIN);

  if (sensorState == LOW) {  
    // Object detected
    digitalWrite(BUZZER_PIN, HIGH);  // Turn buzzer ON
    Serial.println("Object detected - Buzzer ON!");
  }
  else {
    // No object
    digitalWrite(BUZZER_PIN, LOW);   // Turn buzzer OFF
    Serial.println("No object - Buzzer OFF");
  }

  delay(100);
}
```
## ▶️ How to Run

1. Open **Arduino IDE**
2. Go to **Tools → Board → Arduino UNO**
3. Select the correct **COM Port**
4. Copy and paste the code into the Arduino IDE
5. Click **Upload**
6. Move your hand near the IR sensor — the **buzzer will beep**

---

## 📷 Project Overview

This project can be used for:

- Simple motion detection
- Doorway alert system
- Visitor notification
- School / college mini-project
- Obstacle detection demos

---

---

## 📝 License (Optional)

You can add the **MIT License** so anyone can freely use, modify, and distribute your code.

---

## 🚀 Future Improvements

You can expand this project with:

- 🔆 Add LEDs along with the buzzer
- 🪜 Staircase lighting system using IR sensors
- 📡 Replace IR with an ultrasonic sensor
- 🔔 Custom buzzer beep patterns
- 📱 IoT alerts using ESP32 or WiFi modules

---

## 🤝 Contributing

Contributions are welcome!  
Feel free to fork the repository, improve the code, and submit a pull request.


