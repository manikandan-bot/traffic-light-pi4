# Experiment 2: Traffic Light Control System Using Raspberry Pi 4
## Name: MANIKANDAN T
## Reg No: 212224110037
# Aim

To design and simulate a traffic light control system using Raspberry Pi 4 by interfacing Red, Yellow, and Green LEDs and implementing a programmed sequence to control traffic signal operations.

# Components Required

1. Raspberry Pi 4
2. Red LED
3. Yellow LED
4. Green LED
5. Three 220Ω resistors
6. Breadboard
7. Connecting wires
8. Raspberry Pi OS
9. Python programming environment

# Theory

A traffic light control system is an embedded system used to regulate the movement of vehicles at road intersections. It uses three different coloured lights to indicate traffic conditions and ensure the safe movement of vehicles.

In this experiment, Raspberry Pi 4 acts as the main controller, and three LEDs are used to represent the traffic signals. The LEDs are connected to the GPIO (General Purpose Input/Output) pins of Raspberry Pi 4.

Python programming is used to control the LEDs through GPIO operations. The program executes a predefined sequence using conditional statements and time-delay functions.

The three traffic signal indications are:

- **Red Light:** Indicates that vehicles must stop.
- **Yellow Light:** Indicates that vehicles must slow down and prepare to stop.
- **Green Light:** Indicates that vehicles can proceed.

The Raspberry Pi switches the LEDs ON and OFF according to the programmed sequence. Time delays are introduced between signal changes to represent the duration of each traffic signal.

This experiment demonstrates GPIO interfacing, digital output control, sequential programming, and embedded system applications in traffic management.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/79ae81ae-c936-44dd-97ee-00f2f730b9c9" />

# Working Principle

The traffic light system operates based on a predefined sequence programmed into Raspberry Pi 4.

1. Raspberry Pi initializes the GPIO pins connected to the three LEDs.
2. Initially, the Red LED is switched ON, indicating STOP.
3. After the specified time delay, the Red LED is switched OFF and the Green LED is switched ON, indicating GO.
4. After the green signal duration, the Green LED is switched OFF and the Yellow LED is switched ON, indicating WAIT.
5. After the yellow signal duration, the Yellow LED is switched OFF and the Red LED is switched ON again.
6. The sequence repeats continuously.

**Traffic signal sequence:**

**RED – STOP** Vehicles must stop.

**YELLOW – WAIT** Prepare for the next signal.

**GREEN – GO** Vehicles can proceed.

The programmed sequence: Red → Green → Yellow → Red.

# Procedure

Step 1: Configure Raspberry Pi 4

1. Switch ON Raspberry Pi 4.
2. Open the Raspberry Pi operating system.
3. Open the Python programming environment or terminal.
4. Ensure that the GPIO library is installed.

Step 2: Interface the LEDs

1. Place three LEDs (Red, Yellow, and Green) on the breadboard.
2. Connect the anode of the Red LED to GPIO 17 (Physical Pin 11) through a 220Ω resistor.
3. Connect the anode of the Yellow LED to GPIO 27 (Physical Pin 13) through a 220Ω resistor.
4. Connect the anode of the Green LED to GPIO 22 (Physical Pin 15) through a 220Ω resistor.
5. Connect the cathode of all three LEDs to GND.
6. Verify the connections.

Step 3: Develop the Python program

1. Import the `RPi.GPIO` and `time` libraries.
2. Configure the GPIO numbering mode using BCM.
3. Define separate GPIO pins for the Red, Yellow, and Green LEDs.
4. Configure all three GPIO pins as output pins.
5. Switch ON the Red LED initially.
6. Use `time.sleep()` to introduce a delay.
7. Switch OFF the Red LED and switch ON the Green LED.
8. After the specified delay, switch OFF the Green LED and switch ON the Yellow LED.
9. After the yellow signal duration, switch OFF the Yellow LED and switch ON the Red LED.
10. Place the sequence inside a continuous loop to repeat the traffic signal operation.

Step 4: Execute the program

1. Run the Python program on Raspberry Pi 4.
2. Observe the Red LED switching ON initially.
3. Verify that the Green LED switches ON after the red signal duration.
4. Observe the Yellow LED switching ON after the green signal duration.
5. Verify that the Red LED switches ON again.
6. Observe the continuous repetition of the traffic signal sequence.

Step 5: Verify the output

1. Check the operation of all three LEDs.
2. Verify the correct sequence of traffic signal changes.
3. Observe the time delay between signal transitions.
4. Confirm that only the intended traffic signal LED is ON at each stage.

# Output
## Python code
```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)

red = 17
yellow = 27
green = 22

GPIO.setup(red, GPIO.OUT)
GPIO.setup(yellow, GPIO.OUT)
GPIO.setup(green, GPIO.OUT)

while True:
    GPIO.output(red, 1)
    GPIO.output(yellow, 0)
    GPIO.output(green, 0)
    time.sleep(5)

    GPIO.output(red, 0)
    GPIO.output(yellow, 0)
    GPIO.output(green, 1)
    time.sleep(5)

    GPIO.output(red, 0)
    GPIO.output(yellow, 1)
    GPIO.output(green, 0)
    time.sleep(2)

```
## Circuit Connection
<img width="895" height="615" alt="Screenshot 2026-12-07 143528" src="https://github.com/user-attachments/assets/6f7d8df3-5416-4ada-bd2a-42540d3e597e" />

## Code Execution Output
<img width="572" height="573" alt="image" src="https://github.com/user-attachments/assets/f8821a5c-b166-4fbb-8c0b-0a1cef6706e5" />



<img width="587" height="662" alt="image" src="https://github.com/user-attachments/assets/603b6313-c7b9-4e6a-8142-d8b91c245ba6" />

<img width="565" height="611" alt="image" src="https://github.com/user-attachments/assets/9b23a877-b7d5-4b23-b311-247d6b238ce6" />


# Result

The traffic light control system was successfully designed and simulated using Raspberry Pi 4. The Red, Yellow, and Green LEDs were interfaced with the GPIO pins and controlled through a Python program. The LEDs operated in the predefined sequence with appropriate time delays, demonstrating the working of a basic automated traffic signal system.
