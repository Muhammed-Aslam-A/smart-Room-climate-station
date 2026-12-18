This is an Arduino-based room monitoring and control project built and simulated in Wokwi. An Arduino Uno reads room conditions and shows them on a display. It can also react on its own or take commands from a Java desktop app over USB Serial.
Hardware
•	Arduino Uno is the main controller.
•	DHT22 temperature and humidity sensor is on pin 2. The code notes that the real lab sensor (KS0034, a DHT11) needs  DHT22  changed to  DHT11 .
•	Push button is on pin 3 with an internal pull-up. It toggles the state.
•	Red LED is on pin 8 and works as a status indicator.
•	Buzzer is on pin 9 and sounds the alarm.
•	Servo motor is on pin 10 and simulates a window opening and closing.
•	Light sensor module is on analog pin A0.
•	I2C LCD (16x2, address 0x27) shows the “Room Station” and “READY” status and live readings.
How it works
•	The Arduino sends a line of data every 2 seconds ( SEND_INTERVAL = 2000  ms) over Serial at 9600 baud. Each line ends with  \n .
•	Auto mode is on by default. When the temperature goes above the 28.0 °C limit, the Arduino opens the window with the servo and sounds the alarm.
•	When auto mode is off, the Java app controls everything by sending commands over Serial.
•	The button is debounced in software, so it reads cleanly.
Software
•	The Arduino sketch uses the  Servo ,  Wire ,  LiquidCrystal_I2C  and DHT libraries.
•	A Java application on the PC receives the sensor data and sends commands back. This makes the project a hardware and software integration for a course project.
Short version
A smart room climate station that measures temperature, humidity and light. It shows the readings on an LCD, opens a servo-driven window and sounds an alarm when it gets too hot, and can be controlled remotely from a Java app over USB Serial.
