# Project Wiki: Arduino Game Display with nRF24L01 Communication

## Overview

This wiki provides detailed documentation for the Arduino Game Display project, which utilizes nRF24L01 communication modules to facilitate communication between multiple Arduino nodes. The project aims to create a game display system incorporating various sensors and an LCD_I2C display for showcasing game states and point values.

## Table of Contents

1. [Components Used](#components-used)
2. [Functionality](#functionality)
3. [Communication Protocol](#communication-protocol)
4. [Usage](#usage)
5. [Future Improvements](#future-improvements)
6. [Contributors](#contributors)
7. [License](#license)

## Components Used

The project utilizes the following components:

- Arduino boards (node00, node01, node02)
- nRF24L01 wireless modules
- LCD_I2C display
- Ultrasonic sensor (used with node02)
- Button (used with node01 for sending points, and with node00 for resetting score)

### Pinout:

- **nRF24L01 Module**:
  - VCC: Connect to 3.3V
  - GND: Connect to GND
  - CE (Chip Enable): Connect to pin 7 (CE) on Arduino
  - CSN (Chip Select Not): Connect to pin 8 (CSN) on Arduino
  - MOSI (Master Out Slave In): Connect to pin 11 (MOSI) on Arduino
  - MISO (Master In Slave Out): Connect to pin 12 (MISO) on Arduino
  - SCK (Serial Clock): Connect to pin 13 (SCK) on Arduino

## Functionality

The main functionalities of the project include:

1. **Communication Protocol:** Utilizing nRF24L01 modules, the system establishes communication between three Arduino nodes (node00, node01, node02).

2. **Sensor Integration:** The system incorporates various sensors to determine point values and game states. Node02 utilizes an ultrasonic sensor to send points, while node01 uses a button to send points.

3. **Game State Determination:** Through sensor inputs, the Arduino nodes collectively determine the game state, including whether the game is ongoing or has ended.

4. **LCD Display:** The Arduino node00 acts as the receiver and is connected to an LCD_I2C display. This display showcases point values and signals when the game is over or ongoing.

5. **Point Input:** Nodes 01 and 02 send points to the receiver node00 using different input methods - node01 uses a button press, while node02 utilizes an ultrasonic sensor.

6. **Score Reset:** Node00 features a button for resetting the score to 0.

## Communication Protocol

The communication between Arduino nodes is achieved using the nRF24L01 wireless modules. These modules facilitate reliable and efficient data transfer between the nodes, enabling seamless coordination and synchronization of game states, point values, and other relevant data.

## Usage

To utilize the system:

1. Connect the Arduino boards (node00, node01, node02) and nRF24L01 modules as per the wiring diagram provided with the code.

2. Upload the respective Arduino sketches to each node, ensuring proper configuration and initialization of the nRF24L01 modules.

3. Power on the system and monitor the LCD_I2C display connected to node00 for game status and point values.

4. Interact with the sensors or input devices configured in the system to affect game states, point values, and other functionalities as desired.

## Future Improvements

Future enhancements to the project could include:

- Fine-tuning sensor integration for improved accuracy and reliability.
- Implementing additional features such as player identification or customizable game modes.
- Enhancing user interface elements for better user experience and interaction.

## Contributors

- [Your Name/Organization](https://yourwebsite.com) - Project Lead

## License

This project is licensed under the [MIT License](LICENSE), granting open-source usage, modification, and distribution under the specified terms.

---

### Add Pictures/Videos

You can enhance this wiki by adding pictures or videos at appropriate sections to provide visual aids for better understanding. Below are suggested spots for adding multimedia content:

1. **Component Setup:** Include pictures of the assembled hardware setup with Arduino boards, nRF24L01 modules, sensors, and buttons.
  
2. **Demo:** Embed a video showcasing the project in action, demonstrating communication between Arduino nodes, input methods, score updates, and score reset functionality.

3. **Future Improvements:** If you have mockups or visualizations of planned enhancements, add them here to provide a clear vision of the project's future direction.

Feel free to edit this wiki and add multimedia content as needed to enrich the documentation.

