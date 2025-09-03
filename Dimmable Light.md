# Dimmable Light Quest - Let There Be (Adjustable) Light! 💡

## Objective
Create a dimmable LED light system using a potentiometer to control brightness.

## Requirements
- Use a potentiometer to read analog values (0-1023)
- Map analog readings to PWM values (0-255) 
- Control LED brightness smoothly using PWM
- Display current brightness values on Serial Monitor

## Expected Output
```
Potentiometer: 512, Brightness: 127
Potentiometer: 768, Brightness: 191
Potentiometer: 256, Brightness: 63
```

## Hints
- Use `analogRead()` for potentiometer input
- Use `analogWrite()` for PWM output to LED
- `map()` function converts between value ranges
- Connect potentiometer signal to analog pin (A0)
- Connect LED to PWM-capable pin (pin 3)

## Bonus Challenge
Add a toggle button that locks the current brightness level. When pressed, it prevents the potentiometer from adjusting brightness. Press again to unlock and resume normal operation.