    
Automatic Light Control Using LDR and Arduino




Project Objective

To automatically control an LED based on the surrounding light intensity using an LDR sensor and Arduino UNO.


Components Used

- Arduino UNO
- LDR (Photoresistor)
- 10kΩ Resistor
- LED
- 220Ω Resistor


Working

The LDR senses the surrounding light intensity and sends an analog signal to Arduino through pin A0.
When the light level is low, the LED turns ON. When the light level is high, the LED turns OFF.


Connections

- LDR sensor: A0 voltage divider connection
- LED: Digital Pin 8
- Resistors: 10kΩ and 220Ω



Tools Used

Tinkercad Circuits
Arduino IDE


Expected Output

The LED automatically turns ON in darkness and OFF in bright light.


Circuit Diagram

See the uploaded Circuit_Diagram.png file.


Arduino Code

See the uploaded LDR_Automatic_Light.ino file.

