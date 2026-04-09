### *A low-cost embedded educational platform for interactive programming learning in offline environments.*

---

## Overview
This project presents the development of an **embedded intelligent system** based on **ESP32 and TinyML**, designed to teach programming concepts in an interactive and offline environment.

The system aims to provide an accessible and portable educational solution, leveraging **Edge Artificial Intelligence** to enhance the learning experience through real-time feedback.

---

## Objectives
- Develop an embedded system for teaching programming logic  
- Implement TinyML models for intelligent response evaluation  
- Provide real-time feedback to users  
- Enable offline learning without internet dependency  

---

## Technologies
- ESP32  
- TinyML  
- TensorFlow Lite for Microcontrollers  
- Arduino IDE / PlatformIO  

---

## Hardware Components
- ESP32  
- LCD Display (16x2 or I2C)  
- LEDs (status indicators)  
- Potentiometer  
- Push buttons  
- Buzzer (optional)  

---

## System Architecture
The system operates through interactive cycles:

1. The system presents a programming challenge  
2. The user inputs a response (buttons or analog input)  
3. The TinyML model processes the input  
4. The system provides feedback:  
   - 🟢 Correct answer  
   - 🔴 Incorrect answer  
5. The user progresses through difficulty levels  

---

## Artificial Intelligence Model
A lightweight classification model is used to:

- Recognize input patterns  
- Classify user responses  
- Assist in adaptive learning  

### Model Pipeline
- Data collection  
- Model training (Python + TensorFlow)  
- Conversion to TensorFlow Lite  
- Deployment on ESP32  

---

## Features
- Multi-level learning system (beginner to advanced)  
- Real-time feedback (visual and sound)  
- Fully offline operation  
- Interactive learning experience  
- Low-cost implementation  

---

## Applications
- Programming education in schools  
- Low-cost educational tools  
- Embedded systems learning  
- Academic and research projects  

---
