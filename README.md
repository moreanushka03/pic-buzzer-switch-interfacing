# Buzzer and Switch Interfacing

A basic embedded project where a push-button switch triggers a buzzer/speaker 
via the PIC16F877A microcontroller — useful as a base module for alarms, 
alert systems, and notification circuits.

## Features
- Switch-triggered buzzer/speaker output
- Simple digital I/O interfacing
- Base module for alarm/security systems

## Hardware Used
- PIC16F877A microcontroller
- Push-button switch
- Speaker/Buzzer
- Crystal oscillator (with 22pF capacitors)
- 330Ω resistor
- Pull-up resistor (10k)

## Software/Tools
- MPLAB IDE / XC8 Compiler
- Embedded C

## Circuit Diagram
![Circuit Diagram](images/buzzer_switch_circuit.png)

## How It Works
1. Push-button switch state is read via a digital input pin.
2. When pressed, PIC16F877A sends an output signal to the speaker pin.
3. Buzzer/speaker sounds as long as the condition is met.

## Pin Connections
| Component     | PIC16F877A Pin |
|----------------|----------------|
| Push button    | RB4            |
| Speaker/Buzzer | RC0            |

(adjust to match your exact wiring)

## How to Run
1. Wire the circuit as per the diagram.
2. Compile and flash the code using MPLAB/XC8.
3. Press the switch — buzzer sounds accordingly.

## Demo
![Demo](images/demo.jpg)
