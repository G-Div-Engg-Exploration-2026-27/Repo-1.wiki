## Electronic Circuit Design: Cirkit Designer

<img width="1536" height="1024" alt="AdobeExpressPhotos_c2811b2d45234bd8997a0ca6b72cab79_CopyEdited" src="https://github.com/user-attachments/assets/022b3640-19b0-4f49-af5c-e2e1a81979a0" />



## Circuit Description:

Circuit Description – Motorized Bubble Making Machine
The circuit is designed for a motorized bubble-making machine using an ESP32 DevKit, a 12V DC power supply, a two-channel relay module, an LM2596 buck converter, two DC gear motors, and a fan.

### 1. Power Supply Section

The circuit is powered by a 12V DC supply. The positive terminal is connected through a fuse rated up to 5A and a normally closed (NC) emergency stop switch. The fuse protects the circuit from excessive current, while the emergency stop switch disconnects the power supply during an emergency.

A 470–1000 µF capacitor, rated at 25V or higher, is connected across the supply to reduce voltage fluctuations and provide stable operation.


### 2. Voltage Regulation

The 12V supply is connected to an LM2596 buck converter, which steps down the voltage from 12V to 5V.
The regulated 5V output is used to power the ESP32 and relay module, ensuring safe and stable operation of the control circuit.

### 3. ESP32 Control Section

The ESP32 DevKit acts as the main controller of the bubble-making machine.
- It receives the input signal from the start push button.
- It processes the programmed instructions.
- It sends control signals to the relay module.
- It controls the operation of the motors and fan.
The start button is connected to a GPIO pin of the ESP32 and is used to initiate the bubble-making process.


### 4. Relay Module
A two-channel relay module is connected to the ESP32. The relay module acts as an electrically controlled switch for operating the motors and fan.
The ESP32 sends signals to the relay inputs, which activate or deactivate the connected loads according to the programmed sequence.


### 5. Motor and Fan Operation
The circuit consists of three main output devices:
- Motor 1 – Wand Drive: Rotates the bubble-making wand mechanism using a gear arrangement.
- Motor 2 – Fan Movement: Operates the mechanism responsible for moving the fan or its assembly.
- Fan – Blowing Bubbles: Produces airflow to blow air through the bubble solution and generate bubbles.
The motors and fan are supplied from the appropriate power source, while the relay module controls their switching.


### 6. Protection Diodes
The 1N4007 diodes are connected across the DC motor circuits to protect the relay contacts and control circuit from voltage spikes generated when the motors are switched off.
These diodes are known as flyback diodes and help protect electronic components from inductive voltage surges.


### 7. Working Principle
When the start button is pressed, the ESP32 receives the input signal and activates the relay module. The relay switches ON the connected motors and fan.
Motor 1 rotates the bubble wand mechanism, while Motor 2 operates the fan movement mechanism. The fan produces airflow, allowing the rotating wand to pass through the bubble solution and create bubbles.

The machine continues operating according to the programmed instructions. When the emergency stop switch is pressed, the power supply to the circuit is interrupted, stopping the operation of the machine.