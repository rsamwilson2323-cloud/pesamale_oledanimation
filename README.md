# 🎬 PESAMALE OLED ANIMATION

> A fast-paced monochrome animation displayed on a 128×64 SSD1306 OLED using Arduino.

## 📌 Project Overview

PESAMALE OLED Animation is an Arduino-based display project that brings a custom animation to life using a compact SSD1306 monochrome OLED screen. It uses **392 individual bitmap frames** to create a continuous animation with smooth frame transitions.

The animation is programmed using Arduino C++ and displayed through I2C communication with the OLED module.

## ✨ Features

- 392 custom monochrome bitmap frames
- 128×64 pixel OLED resolution
- Continuous looping animation
- 67 ms frame interval
- Approximately 15 frames per second
- I2C-based display communication
- Compact bitmap storage using PROGMEM
- Real-time frame rendering using Arduino

## 🛠️ Hardware Requirements

| Component | Description |
|---|---|
| Arduino Board | Arduino Uno or compatible board |
| OLED Display | 0.96-inch SSD1306 |
| Resolution | 128×64 pixels |
| Communication | I2C |
| Jumper Wires | For connections |
| USB Cable | Programming and power |

## 📚 Software & Libraries

- Arduino IDE
- Adafruit GFX Library
- Adafruit SSD1306 Library
- Wire Library

## 🔌 Circuit Connection

The OLED display communicates with the Arduino through the I2C interface.

| OLED Pin | Arduino Uno |
|---|---|
| VCC | 5V (if supported by the module) |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

*Refer to `circuit.png` for the project circuit diagram. Check your OLED module's voltage requirements before connecting it.*

## ⚙️ Working Principle

1. The Arduino initializes the SSD1306 OLED display.
2. The program stores 392 bitmap frames in program memory.
3. Each frame is transferred to the OLED display using the Adafruit graphics libraries.
4. A 67 ms interval controls the animation playback.
5. After displaying the final frame, playback returns to the first frame.
6. This process repeats continuously to create a looping animation.

## 🚀 Getting Started

1. Download or clone this repository.
2. Install the required Arduino libraries.
3. Connect the SSD1306 OLED display to the Arduino using I2C.
4. Open `pesamale_oledanimation.ino` in Arduino IDE.
5. Select your Arduino board and COM port.
6. Upload the sketch.
7. Watch the animation run on the OLED display!

## 📂 Repository Structure

```text
pesamale_oledanimation/
│
├── pesamale_oledanimation.ino
├── circuit.png
├── README.md
└── LICENSE
```

## 🧰 Technologies Used

- Arduino C++
- Arduino IDE
- SSD1306 OLED Display
- Adafruit GFX
- Adafruit SSD1306
- I2C Communication
- Bitmap Graphics

## 🎯 Project Objective

To demonstrate how custom bitmap graphics, embedded programming, and OLED display technology can be combined to create continuous animations using an Arduino microcontroller.

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

**Developed with ❤️ using Arduino and OLED technology.**
