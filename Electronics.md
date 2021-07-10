

# Main Board
![Main Board - 3D View](https://github.com/CoEmergenceLab/PhylumScope/blob/main/img/pcb_3d.PNG)
 - The joystick is used to control the X-axis and Y-axis movement whereas the two push buttons are used to control the Z-axis movement.
 - The TB6612 motor driver is used to drive the 12V, 200 steps/rev stepper motor that moves the platform along the Z-axis.
 - The X-axis and Y-axis movement is driven by two 5V servo motors.
 - Ports are available for two petri dish illumination LEDs.
 - Two external hall effect sensors are used to define the Z-axis limits. An LED is used to indicate if the platform is at either limit.
 - (Optional) An external controller can be connected to control the X, Y, and Z-axis. 
 - The main board is powered by a 12VDC, 1A supply. The Teensy3.2 is powered via the micro-USB port.  
![Main Board - Schematic](https://github.com/CoEmergenceLab/PhylumScope/blob/main/img/schematic.png)

## Bill of Materials
The BOM includes all the electronic components needed for the Main Board and the two hall effect sensor breakout boards. 
| #  | Designator         | Qty | Part                         | Description/Value                   |
|----|--------------------|-----|------------------------------|-------------------------------------|
| 1  | U1                 | 1   | Teensy 3.2                   | Microcontroller Dev Board           |
| 2  | U2                 | 1   | Adafruit TB6612              | 1.2A Motor Driver                   |
| 3  | U3                 | 1   | Adafruit Joystick            |                                     |
| 4  | U4                 | 1   | LM7805                       | 5V Linear Voltage Regulator, TO-220 |
| 5  | SW1, SW2           | 2   | Push Button                  | 12mm                                |
| 6  |                    | 2   | SG-90 Servo Motors           | 5V                                  |
| 7  |                    | 1   | Stepper Motor                | 12V, 350mA, 200steps/rev, NEMA-17   |
| 8  | LED1, LED2         | 2   | LED 10mm                     |                                     |
| 9  | LED3               | 1   | LED 5mm                      |                                     |
| 10 |                    | 2   | US5881LUA Hall Effect Sensor | TO-92                               |
| 11 | RV1                | 1   | Potentiometer                | 10k                                 |
| 12 | R1, R2, R5, R6     | 4   | Resistor                     | 10k                                 |
| 13 | R3, R4, R7, R8     | 4   | Resistor                     | 220E                                |
| 14 | C1, C4, C5, C6     | 4   | Capacitor                    | 0.1uF                               |
| 15 | C2, C3             | 2   | Capacitor                    | 47uF                                |
| 16 | C7, C9             | 2   | Capacitor                    | 100nF                               |
| 17 | C8, C10            | 2   | Capacitor                    | 4.7nF                               |
| 18 | J1                 | 1   | Barrel Jack Connector        | PCB Mount, Female                   |
| 19 | J3, J4             | 2   | 2-pin Male Header Pin        | 2.54 spacing                        |
| 20 | M1, M2, J5, J6, J7 | 7   | 3-pin Male Header Pin        | 2.54 spacing                        |
| 21 | M3                 | 1   | 4-pin Male Header Pin        | 2.54 spacing                        |
| 22 | J9                 | 1   | 6-pin Male Header Pin        | 2.54 spacing                        |
| 23 |                    | 1   | Power Supply                 | 12VDC, 1A, Male Barrel Jack         |
| 24 |                    | 1   | Heatsink                     |                                     |

## PCB
![Main Board - PCB](https://github.com/CoEmergenceLab/PhylumScope/blob/main/img/layout.png)

The Gerber and drill files required to manufacture the PCB can be found [here](https://github.com/CoEmergenceLab/PhylumScope/tree/main/PCB/PhylumScope/gerbers).

# Breakout Boards
![Breakout - 3D View](https://github.com/CoEmergenceLab/PhylumScope/blob/main/img/breakouts_pcb_3d.PNG)
 - 2 Hall Effect Sensor Boards
 - 1 External Controller (Optional)
 
## Hall Effect Sensor Board
The two hall effect sensor breakouts can be mounted to the top and bottom of the Z-axis mechanism. They are used to detect if the Z-axis platform has reached the maximum limits to prevent any damage to the mechanism.  

## External Joystick Controller (Optional)

 To increase the physical range of the user controls, a wired external controller can be attached to the main board. 
 - There are two joysticks. One for the X and Y-axis and the other for Z-axis control.
 - An LED is used to indicate if the Z-axis limits have been reached.
 - **Do not connect the Joystick/Push Buttons to the Main Board, if you plan to use the External Controller.**
![Breakouts - Schematic](https://github.com/CoEmergenceLab/PhylumScope/blob/main/img/breakouts_schematic.png)

### Bill of Materials
| # | Designator | Qty | Part                  | Description/Value |
|---|------------|-----|-----------------------|-------------------|
| 1 | U1, U2     | 2   | Adafruit Joystick     |                   |
| 2 | D1         | 1   | LED 5mm               |                   |
| 3 | J1         | 1   | 6-pin Male Header Pin | 2.54 spacing      |

## PCB
The Gerber and drill files required to manufacture the PCB can be found [here](https://github.com/CoEmergenceLab/PhylumScope/tree/main/PCB/Breakouts/gerbers).