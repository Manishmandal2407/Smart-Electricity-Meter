# Smart-Electricity-Meter
⚡ IoT-Based Smart Electricity Meter

An IoT-enabled Smart Electricity Meter that measures real-time voltage, current, power, and energy consumption and displays the data on a mobile/web dashboard.
The system helps users monitor electricity usage remotely, reduce power wastage, and enable smart energy management.

📌 Features
📊 Real-time monitoring of Voltage, Current, Power, and Energy
🌐 Live data transmission using Wi-Fi (IoT)
📱 Remote monitoring through mobile/web dashboard
⚠️ Power usage awareness for energy saving
🔄 Continuous real-time updates
🧠 Low-cost and scalable solution

🛠️ Hardware Components Used
-ESP32 – Microcontroller with built-in Wi-Fi
-ACS712 Current Sensor – Measures AC current
-ZMPT101B Voltage Sensor – Measures AC voltage
-Breadboard & Jumper Wires
-Power Supply

💻 Software & Technologies
-Arduino IDE – Programming ESP32
-Embedded C/C++
-Blynk / IoT Cloud Platform (for dashboard)
-Wi-Fi Communication
-Serial Monitor (Debugging)

⚙️ System Architecture
1.Voltage and current sensors measure electrical parameters
2.ESP32 processes sensor data
3.Calculations are performed for:
RMS Voltage
RMS Current
Power (P = V × I)
4.Data is sent via Wi-Fi to the IoT dashboard
5.Users monitor readings remotely in real time

📊 Applications
1.Smart homes
2.Energy monitoring systems
3.Industrial power monitoring
4.Electricity consumption analysis
5.Power theft detection (future scope)

🔮 Future Enhancements
📡 Cloud data storage & analytics
📱 Android/iOS app integration
⚠️ Over-current & overload alerts
🧾 Automatic electricity bill calculation
🔐 Secure authentication (JWT / API keys)
