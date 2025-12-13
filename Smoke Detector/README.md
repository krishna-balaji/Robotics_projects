# 🔔 MQ-135 Gas / Smoke Detector with Buzzer (Arduino Uno)

This project demonstrates how to use an **MQ-135 Gas Sensor Module** with an **Arduino Uno** to detect **smoke or harmful gases** and trigger a **buzzer alarm** using the sensor’s **digital output (DO)**.

The buzzer turns **ON only when gas/smoke is detected** and stays **OFF in normal air**.

---

## 📦 Components Used
- Arduino Uno  
- MQ-135 Gas Sensor Module  
  - Detects **NH₃, Alcohol, Benzene, Smoke, CO₂**
- Active Buzzer  
- Jumper Wires  
- USB Cable  

---

## 🔌 Wiring Connections

### MQ-135 → Arduino Uno
| MQ-135 Pin | Arduino Pin |
|-----------|------------|
| VCC | 5V |
| GND | GND |
| DO | D8 |

### Buzzer → Arduino Uno
| Buzzer Pin | Arduino Pin |
|-----------|------------|
| + | D7 |
| – | GND |

---

## ⏳ Sensor Warm-Up (IMPORTANT)
The MQ-135 sensor has an internal heater and **must warm up before testing**.

- Initial power-on warm-up: **3–5 minutes**
- During warm-up, DO output may behave incorrectly
- Always adjust sensitivity **after warm-up**

---

## 🎛️ Adjusting Sensitivity (DO Threshold)
1. Keep the sensor in **clean air**
2. Slowly turn the **blue potentiometer** on the module
3. Stop when the **DO LED turns OFF**
4. Introduce smoke or breath → **DO LED should turn ON**

This ensures the buzzer triggers **only when gas is detected**.

---

## 💻 Arduino Code

```cpp
const int GAS_DO = 8;      // Digital output from MQ-135
const int BUZZER_PIN = 7; // Buzzer pin

void setup() {
  pinMode(GAS_DO, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
}

void loop() {
  if (digitalRead(GAS_DO) == HIGH) {
    digitalWrite(BUZZER_PIN, HIGH);   // Gas detected
  } else {
    digitalWrite(BUZZER_PIN, LOW);    // No gas
  }
}
```
## 🧪 How to Test
- Light an **incense stick** and bring smoke near the sensor  
- **OR** gently blow breath (**CO₂**) onto the sensor  

### When gas is detected:
- **DO LED** turns **ON**
- **Buzzer** sounds

### When gas is removed:
- **Buzzer** turns **OFF**

⚠️ **Safety Warning:**  
Do **not** burn plastic or inhale smoke.

---

## 📋 Expected Behavior

| Condition | DO LED | Buzzer |
|---------|-------|--------|
| Clean air | OFF | OFF |
| Gas / smoke present | ON | ON |
| Gas removed | OFF | OFF |

---

## 🛠️ Troubleshooting
- **Buzzer always ON** → Adjust potentiometer  
- **No response** → Wait longer for warm-up  
- **Upload issues** → Remove connections from pins **0 & 1**  
- **Clone Arduino** → Try **ATmega328P (Old Bootloader)**  

---

## 🚀 Future Improvements
- Add LED indicator  
- Send alert via WiFi (**ESP8266 / ESP32**)  
- Display gas level on **LCD / OLED**  
- Add delay & latch for fire alarm use  
