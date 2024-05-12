# Project Wiki: Arduino Game Display with nRF24L01 Communication

## Overview

This wiki provides detailed documentation for the Arduino Game Display project, which utilizes nRF24L01 communication modules to facilitate communication between two Arduino nodes. The project creates a game display system incorporating piezo vibration sensors sensors and an LCD_I2C display for showcasing game states and point values.

## Table of Contents

1. [Components Used](#components-used)
2. [Pinout](#pinout)
3. [Circuit Images](#circuit-images)
4. [Communication Protocol](#communication-protocol)
5. [Resources Used](#resources-used)

## Components Used

The project utilizes the following components:

- Arduino boards (node00, node01)
- nRF24L01 wireless modules
- LCD_I2C display
- Vibration Piezo sensors(Used for detecting if ball fell through a hole)
- Button (used with node00 for resetting score)

## Pinout:

- **nRF24L01 Module**:
  - VCC: Connect to 3.3V
  - GND: Connect to GND
  - CE (Chip Enable): Connect to pin 7 (CE) on Arduino
  - CSN (Chip Select Not): Connect to pin 8 (CSN) on Arduino
  - MOSI : Connect to pin 11 (MOSI) on Arduino
  - MISO : Connect to pin 12 (MISO) on Arduino
  - SCK (Serial Clock): Connect to pin 13 (SCK) on Arduino

## Circuit Images

node00: 
This node is used as the receiver in this project. It has a nRF24L01 module connected to it which is powered by the 3.3v connection pin on the Arduino and put into the red breadboard for the nRF chip to use. The LCD seen at the top is connected to the breadboard which has a 5v Rail and a GND rail for the button and the LCD. The LCD is connected from A4 - SDA , and A5 - SCL.  The button is connected to digital pin 5. 

![node00](https://github.com/radabacc/ECE484_IndividualFinal/blob/main/node00.jpg "node00")

node01: 
This node is used as the transmitter in this project. It has a nRF24L01 module connected to it which is powered by the 3.3v connection pin on the Arduino and put into the black breadboard for the nRF chip to use. It has wires leading to the inside piezo sensors which are attached below the playfield and connected into Digital pins 4,5,6. It also sends a 5v wire and a GND wire for them all to connect to in rails on a breadboard on the bottom of the playfield.

![node01](https://github.com/radabacc/ECE484_IndividualFinal/blob/main/node01.jpg "node01")

## Functionality

1. **Sensor Integration:** The system incorporates piezo vibration sensors to determine point values. 

2. **LCD Display:** The Arduino node00 acts as the receiver and is connected to an LCD_I2C display. This display showcases point values and signals when the game is over or ongoing.

3. **Score Reset:** Node00 features a button for resetting the score to 0.

## Communication Protocol

The communication between Arduino nodes is achieved using the nRF24L01 wireless modules. These modules facilitate reliable and efficient data transfer using SPI between the nodes, enabling seamless coordination and synchronization of point values. 

## Resources Used
   1. [Datasheet](https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf)
   2. [Helpful website](https://howtomechatronics.com/tutorials/arduino/arduino-wireless-communication-nrf24l01-tutorial/#google_vignette)

