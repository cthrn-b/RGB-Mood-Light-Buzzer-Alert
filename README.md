# Colorful Emotions: RGB Mood Light with Buzzer Alert

This Arduino project creates an RGB mood light that changes colors with each button press and plays a corresponding buzzer tone. Perfect for beginners learning about PWM, digital inputs, and sound feedback.

## Components Used
- Arduino Uno
- RGB LED (Common Cathode)
- 220Ω resistors (for RGB pins) 1 piece per pin
- Piezo Buzzer
- Push Button
- Breadboard & Jumper Wires

## Circuit Connections
- Red LED pin -> Arduino pin 9 (PWM)
- Green LED pin -> Arduino pin 10 (PWM)
- Blue LED pin -> Arduino pin 11 (PWM)
- Buzzer -> Arduino pin 8 and GND
- Push Button -> Arduino pin 2 and GND (use internal pull-up)

## How it Works
On every button press, the state changes:
1. Green LED + 1000 Hz tone
2. Blue LED + 1500 Hz tone
3. Red LED + 800 Hz tone
4. Off (no light or sound)

## Tinkercad
You can test the circuit virtually on [Tinkercad Circuits](https://www.tinkercad.com/).

## License
MIT License

## Author
Catherine Bugarin
