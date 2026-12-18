# ECE 528 Final Project: Bluetooth-Controlled Robot

**California State University, Northridge**  
**Department of Electrical and Computer Engineering**

**Authors:** Aolany Acosta and Hernan Zapien Robles  
**Course:** ECE 528/L – Robotics and Embedded Systems

## Project Overview

This project implements wireless motion control for a TI-RSLK MAX robot using the MSP432P401R microcontroller and an Adafruit Bluefruit LE UART Friend.

The Bluefruit Connect mobile application sends the phone's accelerometer measurements to the robot through Bluetooth Low Energy. The BLE module forwards each accelerometer packet to the MSP432 through UART.

The MSP432 decodes the X, Y, and Z measurements and converts the phone's tilt into motor direction and speed commands. Differential motor control allows the robot to combine forward or backward movement with left or right steering.

## System Architecture

```text
Mobile Device
      |
Bluetooth Low Energy
      |
Adafruit Bluefruit LE UART Friend
      |
EUSCI_A3 UART at 9600 baud
      |
MSP432P401R
      |
GPIO direction signals and Timer_A0 PWM
      |
Motor Driver
      |
Left and Right DC Motors
```

## Required Hardware

- TI MSP432P401R LaunchPad
- TI-RSLK MAX robot chassis
- Adafruit Bluefruit LE UART Friend
- Left and right DC gearmotors
- Motor driver
- Mobile device with the Bluefruit Connect application
- USB-A to Micro-USB cable
- Jumper wires

## BLE UART Connections

| Bluefruit Pin | MSP432 Connection | Purpose |
|---|---|---|
| `MOD` | P1.6 | Bluefruit operating-mode control |
| `CTS` | GND | Enables Bluefruit UART transmission |
| `TXO` | P9.6 | UART data from Bluefruit to MSP432 RX |
| `RXI` | P9.7 | UART data from MSP432 TX to Bluefruit |
| `VIN` | 3.3 V | Module power |
| `RTS` | Not connected | Hardware flow control not used |
| `GND` | GND | Common ground |
| `DFU` | Not connected | Firmware-update mode not used |

## Communication Interfaces

The project uses the following interfaces:

- **Bluetooth Low Energy:** Transfers accelerometer measurements from the mobile device to the Bluefruit module.
- **UART:** Transfers the received accelerometer packet from the Bluefruit module to the MSP432 at 9600 baud.
- **GPIO:** Controls the direction and enable inputs of the motor driver.
- **PWM:** Timer_A0 adjusts the speed of the left and right motors.

## BLE Accelerometer Packet

The Bluefruit Connect application sends a fixed 15-byte accelerometer packet.

| Byte Positions | Contents | Size |
|---|---|---|
| 0–1 | Packet header `!A` | 2 bytes |
| 2–5 | X-axis accelerometer value | 4-byte float |
| 6–9 | Y-axis accelerometer value | 4-byte float |
| 10–13 | Z-axis accelerometer value | 4-byte float |
| 14 | Packet checksum | 1 byte |

The packet contains three 32-bit floating-point accelerometer measurements. The program extracts the values using:

```c
memcpy((void *)&gyroX, &packet[2], 4);
memcpy((void *)&gyroY, &packet[6], 4);
memcpy((void *)&gyroZ, &packet[10], 4);
```

### Why This Packet Is Used

The fixed packet format allows one UART transfer to carry all three phone-axis measurements. Because each value always appears at the same byte position, the MSP432 can decode the packet quickly without parsing text.

The header identifies the packet as accelerometer data, and the checksum helps detect corrupted data. The fixed 15-byte size also allows the program to distinguish complete accelerometer packets from incomplete or unrelated UART data.

## Robot Movement Control

The program uses the phone's X- and Y-axis measurements to control the robot:

| Phone Movement | Robot Response |
|---|---|
| Tilt forward | Move forward |
| Tilt backward | Move backward |
| Tilt left | Steer or rotate left |
| Tilt right | Steer or rotate right |
| Combine X and Y tilt | Move and steer simultaneously |
| Keep phone level | Stop the motors |

A tilt threshold creates a dead zone around the phone's level position. Small sensor variations inside this dead zone do not cause unintended robot movement.

The control algorithm calculates separate PWM duty cycles for the left and right motors. Increasing one wheel's speed while reducing the other allows the robot to turn while continuing to move forward or backward.

## Software Structure

| File or Directory | Purpose |
|---|---|
| `BLE_UART/main.c` | System initialization, packet decoding, and robot movement control |
| `BLE_UART/src/BLE_UART.c` | BLE UART communication driver |
| `BLE_UART/src/Motor.c` | Motor direction and speed control |
| `BLE_UART/src/Timer_A0_PWM.c` | PWM generation for motor-speed control |
| `BLE_UART/src/GPIO.c` | GPIO initialization and peripheral control |
| `BLE_UART/inc/` | Driver header files |
| `BLE_UART/targetConfigs/` | MSP432 target configuration |
| `BLE_UART/.project` | Code Composer Studio project definition |
| `BLE_UART/.cproject` | C/C++ build configuration |

## Building and Flashing

1. Open Code Composer Studio.
2. Select **File → Import**.
3. Select **Code Composer Studio → CCS Projects**.
4. Browse to the repository's `BLE_UART` directory.
5. Import the `Final_Project_528` project.
6. Connect the MSP432 LaunchPad through USB.
7. Build the project.
8. Use **Load** or **Run** to flash the program onto the MSP432.

## Verification and Testing

The project was verified by:

- Confirming BLE communication between the phone and the Bluefruit module
- Receiving 15-byte accelerometer packets through UART
- Decoding the X, Y, and Z floating-point values
- Observing accelerometer values in the serial terminal
- Testing forward and backward movement
- Testing left and right steering
- Testing combined movement and steering
- Confirming that the dead zone stops the robot when the phone is level
- Building and flashing the program successfully in Code Composer Studio

## Final Presentation

The final presentation explains the system architecture, interfaces, BLE accelerometer packet, verification process, demonstration, and project conclusions.

See [`Presentation/ECE_528_Final_Project_Presentation.pptx`](Presentation/ECE_528_Final_Project_Presentation.pptx).

## Authors

- Aolany Acosta
- Hernan Zapien Robles