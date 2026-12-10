# TEMP-controlled-fan
this one was my first project
# 🌡️ Digital Temperature Controlled Fan

## 📌 Project Overview
This project presents an automatic temperature-controlled cooling system designed using digital electronics and hardware-based control logic. It monitors ambient temperature and automatically switches ON a 12V DC fan when the temperature exceeds a user-defined threshold.

The system is implemented entirely using ICs and discrete hardware components without using any microcontroller.

## ⚙️ Components Used
- LM35 – Temperature Sensor
- LM358 – Operational Amplifier
- ADC0809 – 8-bit Analog-to-Digital Converter
- IC 7485 – 4-bit Magnitude Comparator (Cascaded)
- L293D – H-Bridge Motor Driver
- 8-Position DIP Switch – Temperature Setpoint Selection
- 12V DC Cooling Fan

## 🔄 Working Principle
1. **Temperature Sensing:** LM35 detects the surrounding temperature and generates an analog voltage.
2. **Signal Amplification:** LM358 amplifies the sensor output.
3. **Analog-to-Digital Conversion:** ADC0809 converts the amplified analog signal into an 8-bit digital value.
4. **Digital Comparison:** Cascaded IC 7485 comparators compare the measured temperature with the user-defined threshold.
5. **Fan Control:** When the measured temperature exceeds the setpoint, the L293D motor driver activates the 12V DC fan.

## ✨ Key Features
- Automatic temperature monitoring.
- User-defined temperature threshold.
- Microcontroller-free implementation.
- Digital logic-based temperature comparison.
- Automatic fan activation based on ambient temperature.

## 🧪 Results
The prototype successfully demonstrated automatic fan control. During testing, the fan remained OFF below the configured threshold of 25°C and switched ON when the detected temperature exceeded it.

## 🛠️ Technologies & Concepts
- Digital Electronics
- Analog Signal Conditioning
- ADC and Digital Logic
- Magnitude Comparison
- Motor Driver Interfacing
- Hardware Circuit Design

## 🎯 Applications
- Electronic equipment cooling.
- Temperature-based ventilation systems.
- Automated cooling applications.
- Industrial thermal management.

## 👨‍💻 Project Contributors
**Jaswant Kumar** and Team  
Department of Electronics and Instrumentation Engineering  
National Institute of Technology Agartala

## 📚 Project Information
- Project Type: Digital Electronics Laboratory
- Estimated Cost: ₹1,000
- Development Duration: Approximately 1 Month

---
**If you find this project interesting, feel free to explore the implementation and circuit design!**
