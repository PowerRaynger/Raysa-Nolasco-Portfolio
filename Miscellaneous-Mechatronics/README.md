<a id="top"></a>

# Miscellaneous Mechatronics Projects

## Table of Contents

1. [1: Signal Reading of IR Remote](#1-signal-reading)
2. [2: LED Toggle with IR Remote](#2-ir-led-toggle)
3. [3: Servo Control with IR Remote](#3-ir-servo-control)
4. [4: DC Motor Control with Potentiometer](#4-potentiometer-dc-motor-control)

---

<a id="1-signal-reading"></a>

## 1: Signal Reading of IR Remote 

### Purpose
Get proper signal readings from IR remote in Thonny Shell.

### Materials and Components
- Raspberry Pi Pico W
- IR Receiver/Remote
- Jumper Wires
- Breadboard

### KiCad Circuit Diagram 
![1-Signal Reading KiCad](Miscellaneous-Mechatronics Images/1-KiCad.png "Signal Reading KiCad")

### Picture
![1-Signal Reading Picture](Miscellaneous-Mechatronics Images/1-Picture.png "Signal Reading Picture")

### Conclusions/Results
The signals were properly read & displayed in Thonny Shell.

### Test with Other Remotes
An LED light remote: the IR receiver can interpret it as a random button or as an error.
![1-Signal Reading Results](Miscellaneous-Mechatronics Images/1-Results.png "Signal Reading Results")

TV remotes: two were tested and all buttons gave “ERROR” because both were not in the same frequency range.

### Test Under Fluorescent Lighting
Fluorescent lights give “Invalid Start Pulse” errors. This error does not conflict with the remote functions (all the buttons still work). That being said, in the future it would be good to create a filter for when the IR receivers are used under fluorescent lights. 

### References
[1] https://docs.sunfounder.com/projects/kepler-kit/en/latest/pyproject/py_irremote.html#py-irremote 

[↑ Back to Table of Contents](#top)

---

<a id="2-ir-led-toggle"></a>

## 2: LED Toggle with IR Remote 

### Introduction/Purpose
- Toggle LED on/off using “POWER” button on IR remote. Done to practice programming buttons on the remote to carry out assigned tasks.
- In this test, the program was also saved as “main.py” on the Pico W to test running code without the Pico being connected to the computer. A 5V battery was used as the power source.

### Materials and Components
- Raspberry Pi Pico W
- IR Receiver/Remote
- LED
- 220 Ohm Resistor 
- Jumper Wires
- Breadboard
- 5V Batter & Holder
- Li-Po Charger

### KiCad Circuit Diagram 
![2-IR LED Toggle KiCad](Miscellaneous-Mechatronics Images/2-KiCad.png "LED Toggle with IR Remote KiCad")

### Picture
![2-IR LED Toggle Picture](Miscellaneous-Mechatronics Images/2-Picture.png "LED Toggle with IR Remote Picture")

### Code
```python
import time
from machine import Pin, freq
from ir_rx.print_error import print_error
from ir_rx.nec import NEC_8

pin_ir = Pin(17, Pin.IN)
pin_led = Pin(18, Pin.OUT)

def decodeKeyValue(data):
    if data == 0x45:
        pin_led.toggle()
        return "POWER"
    return "ERROR"

# User callback
def callback(data, addr, ctrl):
    if data < 0:  # NEC protocol sends repeat codes.
        pass
    else:
        print(decodeKeyValue(data))

ir = NEC_8(pin_ir, callback)  # Instantiate receiver
ir.error_function(print_error)  # Show debug information

try:
    while True:
        pass
except KeyboardInterrupt:
    ir.close()
```

### Conclusions/Results
The LED turned on and off as expected.

### References
[1] https://docs.sunfounder.com/projects/kepler-kit/en/latest/pyproject/py_irremote.html 

[↑ Back to Table of Contents](#top)

---

<a id="3-ir-servo-control"></a>

## 3: Servo Control with IR Remote 

### Purpose
Control servo movement incrementally, going up when “+” button pressed and down when “-” button pressed on IR remote. Done to practice actuator control. 

### Materials and Components
- Raspberry Pi Pico W
- IR Receiver/Remote
- 9G Servo Motor
- Jumper Wires
- Breadboard

### KiCad Circuit Diagram 
![3-IR Servo Control KiCad](Miscellaneous-Mechatronics Images/3-KiCad.png "Servo Control with IR Remote KiCad")

### Picture
![3-IR Servo Control Picture](Miscellaneous-Mechatronics Images/3-Picture.jpg "Servo Control with IR Remote Picture")

### Video Link
[Servo Control with IR Remote Video](https://youtube.com/shorts/AI0xCWrigEg?feature=share)

### Code
```python
import time
from machine import Pin, freq, PWM
from ir_rx.print_error import print_error
from ir_rx.nec import NEC_8

pin_ir = Pin(17, Pin.IN)

# Set up PWM Pin for servo control
pin_servo = Pin(0)
servo = PWM(pin_servo)

# Set Duty Cycle for Different Angles
max_duty = 7864
min_duty = 1802
step = 600

# Set variable for changing duty and put it at start
duty = 1802
servo.duty_u16(duty)

#Set PWM frequency
frequency = 50
servo.freq (frequency)

def decodeKeyValue(data):
    global duty
    
    if data == 0x09:  # +
        duty += step
        duty = min(duty, max_duty)
        servo.duty_u16(duty)
        return "+"

    if data == 0x15:  # -
        duty -= step
        duty = max(duty, min_duty)
        servo.duty_u16(duty)
        return "-“

# User callback
def callback(data, addr, ctrl):
    if data < 0:  # NEC protocol sends repeat codes.
        pass
    else:
        print(decodeKeyValue(data))

ir = NEC_8(pin_ir, callback)  # Instantiate receiver
ir.error_function(print_error)  # Show debug information

try:
    while True:
        pass
except KeyboardInterrupt:
    ir.close()
    # Turn off PWM 
    servo.deinit()
```

### Conclusions
Angle of servo motor increased/decreased in accordance with button pressed.

### References
[1] https://docs.sunfounder.com/projects/kepler-kit/en/latest/pyproject/py_irremote.html#py-irremote 
[2] https://randomnerdtutorials.com/raspberry-pi-pico-servo-motor-micropython/ 

[↑ Back to Table of Contents](#top)

---

<a id="4-potentiometer-dc-motor-control"></a>

## 4: DC Motor Control with Potentiometer

### Purpose
Control DC motor speed with potentiometer. Done to practice actuator control.  

### Materials and Components
- Raspberry Pi Pico W
- IR Receiver/Remote
- TA6586 Motor Driver Chip
- Simple DC Motor
- Jumper Wires
- Breadboard

### KiCad Circuit Diagram 
![4-Potentiometer DC Motor Control KiCad](Miscellaneous-Mechatronics Images/4-KiCad.png "DC Motor Control with Potentiometer KiCad")

### Video Link
[DC Motor Control with Potentiometer Video](https://youtube.com/shorts/qjN3sOdoY5Y?feature=share)

### Code 
```python
from machine import Pin, PWM, ADC
import time

## Set up
# TA6586 - Motor Driver Chip
icPin1 = Pin(14, Pin.OUT)
icPin2 = Pin(15, Pin.OUT)
fPWM = PWM(icPin2)
rPWM = PWM(icPin1)
fPWM.freq(1000)
rPWM.freq(1000)

# Potentiometer
potentiometer = ADC(Pin(27))

## Initial values
# Read potentiometer and send to DC motor control
potentiometer_val = potentiometer.read_u16()
rPWM.duty_u16(0)
fPWM.duty_u16(potentiometer_val)

# Show power output in %
power_percent = potentiometer_val * 100 / 65535
last_power_percent = -1
print(power_percent)

try:
    while True:
        # Read potentiometer and send to DC motor control
        new_potentiometer_val = potentiometer.read_u16()

        if potentiometer_val != new_potentiometer_val:
            rPWM.duty_u16(0)
            fPWM.duty_u16(new_potentiometer_val) # forward only

        potentiometer_val = new_potentiometer_val

        # Show updated power output in %
        power_percent = potentiometer_val * 100 / 65535
        if round(last_power_percent, 1) != round(power_percent, 1):
            print(power_percent)
            last_power_percent = power_percent

except KeyboardInterrupt:
    print("Program Stopped by User")
    rPWM.duty_u16(0)
    fPWM.duty_u16(0)
    rPWM.deinit()
    fPWM.deinit()
    icPin1.off()
    icPin2.off()
```

### Conclusions
Motor increased/decreased speed in accordance with the potentiometer.

### References
[1] https://toptechboy.com/control-dc-motor-with-raspberry-pi-pico-w-and-ta6586/ 

[↑ Back to Table of Contents](#top)

---

This concludes the miscellaneous mechatronics projects. 
