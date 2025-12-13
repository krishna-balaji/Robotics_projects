# 🪜 Arduino IR Sensor Staircase Lighting (5 LEDs)

A simple Arduino project that simulates a **staircase lighting system** using an **IR obstacle sensor** and **5 LEDs**.

When a person is detected near the IR sensor, the LEDs turn **ON one by one**, creating a staircase animation effect.  
When the person moves away, all LEDs turn **OFF**.

This project is ideal for **Arduino beginners**, **school/college mini-projects**, and learning **digital I/O with animation logic**.

---

## 📌 Features
- IR-based person detection
- 5-step LED staircase animation
- LEDs turn ON sequentially
- LEDs turn OFF automatically when no detection
- Adjustable animation speed
- Tested with Arduino UNO

---

## 🛠️ Components Required
- Arduino UNO (or compatible)
- IR Obstacle Sensor (3-pin)
- 5 × LEDs (any color)
- 5 × 220Ω resistors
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

---

### **LED Connections (Staircase Lights)**

Each LED must be connected **with a 220Ω resistor**.

| LED | Arduino Pin |
|-----|-------------|
| LED 1 | D3 |
| LED 2 | D4 |
| LED 3 | D5 |
| LED 4 | D6 |
| LED 5 | D7 |

### **LED Wiring Pattern**
* Arduino Pin → 220Ω resistor → LED long leg (+)
* LED short leg (–) → GND

``` cpp

All LED ground pins must connect to **Arduino GND**.

---

## 🧾 Arduino Code

```cpp
const int IR_SENSOR_PIN = 9;

// Staircase LEDs (5 LEDs)
const int LED1 = 3;
const int LED2 = 4;
const int LED3 = 5;
const int LED4 = 6;
const int LED5 = 7;

const int stepDelay = 200;   // delay per step (200 ms)

void setup() {
  Serial.begin(9600);

  pinMode(IR_SENSOR_PIN, INPUT);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
  pinMode(LED4, OUTPUT);
  pinMode(LED5, OUTPUT);
}

void loop() {
  int sensorState = digitalRead(IR_SENSOR_PIN);

  if (sensorState == LOW) {
    Serial.println("Person detected — staircase lights ON!");

    digitalWrite(LED1, HIGH);
    delay(stepDelay);

    digitalWrite(LED2, HIGH);
    delay(stepDelay);

    digitalWrite(LED3, HIGH);
    delay(stepDelay);

    digitalWrite(LED4, HIGH);
    delay(stepDelay);

    digitalWrite(LED5, HIGH);
    delay(stepDelay);

    // Keep lights ON while person stays near
    while (digitalRead(IR_SENSOR_PIN) == LOW) {
      delay(50);
    }
  }

  // Turn OFF all LEDs when no person detected
  digitalWrite(LED1, LOW);
  digitalWrite(LED2, LOW);
  digitalWrite(LED3, LOW);
  digitalWrite(LED4, LOW);
  digitalWrite(LED5, LOW);

  Serial.println("No person — staircase lights OFF");
  delay(100);
}
```
## ▶️ How It Works

- The IR sensor monitors for a nearby person
- When a person is detected, Arduino turns the LEDs **ON one by one**
- All LEDs remain **ON** while the person stays near the sensor
- When the person moves away, all LEDs turn **OFF**

---

## ▶️ How to Run

1. Open **Arduino IDE**
2. Select **Tools → Board → Arduino UNO**
3. Select the correct **COM Port**
4. Upload the code to the Arduino
5. Move your hand near the IR sensor to see the **staircase animation**
