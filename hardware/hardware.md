# Hardware

## Version 0

> [!WARNING] 
> This version 0 is only a MVP to be able to develop and test the firmware. It is missing features, like 16V powering of the solenoids.

### Required equipment
- An official arduino UNO (official arduino is required, tests failed on elegoo ones)
- A female 7pin din connector
- 9 electronics male-male wires (for arduino)
- heat shrink tubing
- a bread board
- [optional] wire stripper

### Steps to reproduce

1. Cut one side of 7 wires and strip this side. The other side is aimed to be connected to the arduino.
2. Wire the din connector and mark wires according to the silver reed carriage signals. Instead of soldering the wires into the connector, you can use the heat shrink tubing.
3. Plug the different wires into the arduino pins
    * 1 (ND1) into digital pin 1
    * 2 (KSL) into digital pin 2
    * 3 (DOB) into digital pin 3
    * 4 (CCP) into digital pin 4
    * 5 (HOK) into digital pin 5 
    * 6 (16V) into + column of the bread board
    * 7 (5V) into + column of the bread board
    * 8 (GND) into GND pin of the Arduino
    * the remaining male-male wire from + column of the breadboard to the Arduino's 5V pin.
4. Plug the carriage wire to the female 7pin connector
5. Plug the arduino to USB
6. Flash the arduino with firmware (TODO document how to do)
7. Run Ayab (V1) and launch a knitting

## TODO list for next versions
- handle 16V input signals
- bluetooth or wifi connection
- beeper ?
- led signals ?
