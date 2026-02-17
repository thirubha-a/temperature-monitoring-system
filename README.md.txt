# 🌡 Temperature Monitoring System using Arduino

## 📌 Project Overview
This project measures temperature using a TMP36 temperature sensor and displays the value using Arduino Uno. The system reads analog voltage and converts it into temperature in Celsius.

## 🛠 Components Used
- Arduino Uno
- TMP36 Temperature Sensor
- Breadboard
- Jumper Wires

## 🔌 Circuit Diagram
![Circuit Diagram](circuit.png)

## ⚙ Working Principle
The TMP36 outputs an analog voltage proportional to temperature. Arduino reads this voltage through analog pin A0 and converts it into temperature using ADC conversion. The value is displayed in the Serial Monitor.

## 📊 Output
(Add screenshot of Serial Monitor here if available)

## 🚀 Future Improvements
- Add LCD display
- Add buzzer alert for high temperature
- Send data to mobile using Bluetooth
- Connect to IoT platform
