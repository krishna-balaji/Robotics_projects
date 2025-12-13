# 🐍 Arduino Snake Game (TM1637 + Joystick)

A fun **Snake game** built using **Arduino Uno**, a **joystick**, and a **4-digit TM1637 (3642BS1) 7-segment display**.

This version includes **time-limited food**, a **2-segment snake**, **sound effects**, and **smooth joystick control**.

---

## 🎮 Features

### 🐍 Snake
- **2-segment snake** (head + tail)
- Tail follows the **previous position of the head**
- Movement in **all four directions**:
  - Left
  - Right
  - Up
  - Down
- Snake is displayed as a **bar segment** on the 7-segment display

---

### 🍏 Food
- Only **ONE food** exists at any time
- Food is displayed as a **bar** (top / middle / bottom)
- Food **automatically disappears after 2 seconds**
- If food is not eaten:
  - It disappears
  - A **new food spawns immediately**
  - **Timer resets**

---

### 🎵 Sound & Score
- **Buzzer sound** plays when food is eaten
- **Score increases** on every successful eat
- New food spawns immediately after eating

This keeps the game **fast-paced and engaging**.

---

## ⏱️ Food Auto-Expiry Logic (Key Feature)

### How it works:
1. Food appears on the display  
2. A **timer starts** when food spawns  
3. If the snake does **not** eat the food within **2000 milliseconds (2 seconds)**:
   - Food disappears
   - New food appears instantly  
4. If the snake eats the food before 2 seconds:
   - Score increases
   - Buzzer plays
   - New food spawns immediately  

This ensures the game never becomes slow or boring.

---

## 🧰 Hardware Required
- Arduino Uno  
- TM1637 4-digit 7-segment display (3642BS1)  
- Joystick module  
- Active or passive buzzer  
- Breadboard & jumper wires  

---

## 🔌 Pin Connections

### TM1637 Display
| Display Pin | Arduino Pin |
|------------|-------------|
| CLK | D2 |
| DIO | D3 |
| VCC | 5V |
| GND | GND |

### Joystick
| Joystick Pin | Arduino Pin |
|--------------|-------------|
| VRx | A0 |
| VRy | A1 |
| SW | D4 |
| VCC | 5V |
| GND | GND |

### Buzzer
| Buzzer Pin | Arduino Pin |
|------------|-------------|
| + | D8 |
| − | GND |

> ℹ️ All **GND pins are common**. You can use any GND pin on the Arduino.

---

## 🧠 How the Display Works
- Each digit of the 7-segment display is treated as a **column**
- Each digit has **3 usable bars**:
  - Top bar
  - Middle bar
  - Bottom bar
- This creates a **virtual 4 × 3 grid**, allowing limited but effective 2D movement

---

## 🕹️ Controls

| Action | Joystick |
|------|----------|
| Move Left | Tilt left |
| Move Right | Tilt right |
| Move Up | Tilt up |
| Move Down | Tilt down |
| Reset Game | Press joystick button |

---

## 📂 Code Structure (Simple Explanation)

### `setup()`
- Initializes display, joystick, and buzzer
- Spawns the first food

### `loop()`
- Reads joystick input
- Moves snake and tail
- Checks food collision
- Checks food timeout (2 seconds)
- Updates the display

### `spawnFood()`
- Creates new food at a random position
- Starts the food timer

### `checkFoodTimeout()`
- Removes food if 2 seconds pass without being eaten

### `checkEat()`
- Detects snake–food collision
- Increases score
- Plays sound
- Spawns new food

---

```cpp
#include <TM1637Display.h>

// ------------------------------
// TM1637 DISPLAY
// ------------------------------
const int CLK = 2;
const int DIO = 3;
TM1637Display display(CLK, DIO);

// ------------------------------
// JOYSTICK
// ------------------------------
const int JOY_X = A0;
const int JOY_Y = A1;
const int JOY_SW = 4;

// ------------------------------
// BUZZER
// ------------------------------
const int BUZZER = 8;

// ------------------------------
// SEGMENT BARS
// ------------------------------
const uint8_t BAR_TOP    = 0b00000001;
const uint8_t BAR_MIDDLE = 0b01000000;
const uint8_t BAR_BOTTOM = 0b00001000;

uint8_t getBar(int y) {
  if (y == 0) return BAR_TOP;
  if (y == 1) return BAR_MIDDLE;
  return BAR_BOTTOM;
}

// ------------------------------
// GAME STATE
// ------------------------------
int snakeX = 1;
int snakeY = 1;

int tailX = 1;
int tailY = 2;

int lastSnakeX = 1;
int lastSnakeY = 1;

int lastX = 0, lastY = 0;

int score = 0;

// ------------------------------
// FOOD (ONE ONLY)
// ------------------------------
int foodX, foodY;
uint8_t foodBar;

unsigned long foodStartTime = 0;
const unsigned long FOOD_LIFETIME = 2000;  // 2 seconds

// ------------------------------
void spawnFood() {
  foodX = random(0, 4);
  foodY = random(0, 3);

  int type = random(0, 3);
  if (type == 0) foodBar = BAR_TOP;
  if (type == 1) foodBar = BAR_MIDDLE;
  if (type == 2) foodBar = BAR_BOTTOM;

  // Avoid spawning on head
  if (foodX == snakeX && foodY == snakeY) {
    foodX = (foodX + 1) % 4;
  }

  foodStartTime = millis();  // start timer
}

// ------------------------------
void setup() {
  display.setBrightness(0x0f);
  pinMode(JOY_SW, INPUT_PULLUP);
  pinMode(BUZZER, OUTPUT);

  randomSeed(analogRead(A2));
  spawnFood();
}

// ------------------------------
void loop() {
  readJoystick();
  checkEat();
  checkFoodTimeout();   // NEW FUNCTION
  drawGame();
  delay(120);
}

// ------------------------------
// READ JOYSTICK
// ------------------------------
void readJoystick() {
  int xVal = analogRead(JOY_X);
  int yVal = analogRead(JOY_Y);

  int xDir = 0, yDir = 0;

  if (xVal < 400) xDir = -1;
  else if (xVal > 600) xDir = 1;

  if (yVal < 400) yDir = -1;
  else if (yVal > 600) yDir = 1;

  lastSnakeX = snakeX;
  lastSnakeY = snakeY;

  if (xDir != 0 && lastX == 0) {
    snakeX += xDir;
    if (snakeX < 0) snakeX = 0;
    if (snakeX > 3) snakeX = 3;
  }

  if (yDir != 0 && lastY == 0) {
    snakeY += yDir;
    if (snakeY < 0) snakeY = 0;
    if (snakeY > 2) snakeY = 2;
  }

  tailX = lastSnakeX;
  tailY = lastSnakeY;

  lastX = xDir;
  lastY = yDir;

  if (digitalRead(JOY_SW) == LOW) {
    snakeX = 1;
    snakeY = 1;
    tailX = 1;
    tailY = 2;
    score = 0;
    spawnFood();
  }
}

// ------------------------------
// FOOD DISAPPEARS AFTER 2 SEC
// ------------------------------
void checkFoodTimeout() {
  if (millis() - foodStartTime > FOOD_LIFETIME) {
    spawnFood();  // replace food
  }
}

// ------------------------------
// EAT FOOD CHECK
// ------------------------------
void checkEat() {
  if (snakeX == foodX && snakeY == foodY) {
    score++;
    tone(BUZZER, 1200, 120);
    spawnFood();
  }
}

// ------------------------------
// DRAW EVERYTHING
// ------------------------------
void drawGame() {
  uint8_t segs[4] = {0,0,0,0};

  segs[foodX] = foodBar;          // Draw food
  segs[tailX] = getBar(tailY);    // Draw tail
  segs[snakeX] = getBar(snakeY);  // Draw head (overwrites tail)

  display.setSegments(segs);
}
```
---

## 🚀 Why This Project Is Great for Beginners
- Uses **very simple logic**
- No complex graphics or math
- Teaches:
  - State tracking
  - Timers (`millis()`)
  - Joystick input
  - Display control
- Perfect for:
  - College mini-projects
  - Arduino learning
  - Game logic basics

---

## 🔮 Possible Future Improvements
- 3-segment or longer snake  
- Snake death on wall collision  
- Blinking food  
- High-score memory  
- Speed increase with score  
- OLED or LED matrix version  

---

## 📜 License
This project is **open-source** and free to use for **learning, teaching, and experimentation**.
