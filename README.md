Smart Health Monitoring System Using LPC2129

📌 Project Overview

The Smart Health Monitoring System Using LPC2129 is an embedded systems project designed to monitor essential health parameters such as body temperature, pulse rate, and oxygen saturation (SpO₂).

The system integrates the LPC2129 microcontroller with the LM35 temperature sensor and MAX30102 pulse oximeter to acquire and process health-related data. The measured parameters are displayed on a 16×2 LCD and UART serial terminal. LEDs and a buzzer provide status indications based on predefined threshold conditions.

🎯 Objectives

- Monitor body temperature using the LM35 sensor.
- Measure pulse rate and estimate SpO₂ using the MAX30102 sensor.
- Process sensor data using the LPC2129 microcontroller.
- Display real-time measurements on an LCD and UART terminal.
- Provide visual and audio alerts based on programmed conditions.

🛠️ Hardware Components

Component| Purpose
LPC2129| Main microcontroller
LM35| Body temperature measurement
MAX30102| Pulse rate and SpO₂ measurement
16×2 LCD| Displays measured parameters
LEDs| Visual status indication
Buzzer| Audio alert indication

💻 Software and Tools

Parameter| Technology
Programming Language| Embedded C
IDE| Keil µVision
Microcontroller| LPC2129
ADC| LM35 sensor interfacing
I²C| MAX30102 communication
UART| Serial terminal communication
GPIO| LED and buzzer control

⚙️ Working Principle

1. The LPC2129 microcontroller initializes the sensors and required peripherals.
2. The LM35 sensor provides temperature data through the ADC.
3. The MAX30102 sensor collects Red and IR samples for pulse rate and SpO₂ estimation.
4. The system checks finger presence before performing pulse-oximeter calculations.
5. The processed measurements are displayed on the LCD and UART serial terminal.
6. The microcontroller compares the measured values with predefined threshold conditions.
7. LEDs and the buzzer provide visual and audio indications according to the programmed logic.

✨ Key Features

- Multi-parameter health monitoring.
- Temperature measurement using LM35.
- Pulse rate and SpO₂ estimation using MAX30102.
- Finger-presence detection before SpO₂ calculation.
- LCD and UART serial-terminal output.
- LED and buzzer-based status indication.
- Modular Embedded C implementation.
- Peripheral interfacing using ADC, I²C, UART, and GPIO.

📂 Repository Structure

Smart-Health-Monitoring-System-LPC2129/
│
├── Source_Code/
│   └── Embedded_C_Files/
│
├── Documentation/
│   └── Project_Report.pdf
│
└── README.md

🔮 Future Enhancements

- Improved signal filtering and sensor calibration.
- Long-term health measurement data logging.
- Wireless monitoring capabilities.
- Compact and portable hardware design.
- Integration with a mobile application for remote monitoring.

⚠️ Disclaimer

This project is developed for educational purposes and demonstrates embedded systems concepts and sensor interfacing. It is not intended to replace certified medical equipment or professional medical diagnosis.

👩‍💻 Technologies Used

"Embedded C" "LPC2129" "Keil µVision" "ADC" "I²C" "UART" "GPIO" "LM35" "MAX30102"

Project Domain: Embedded Systems | Healthcare Monitoring | Microcontroller Programming
