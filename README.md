# -Can-based-automotive-dashboard
An Embedded C-based automotive dashboard using three PIC18F4580 microcontrollers communicating through the CAN protocol to monitor vehicle speed, gear position, engine RPM and turn indicator status using CLCD, SSD, ADC, keypads and timer interrupts.
CAN-Based Automotive Dashboard
An automotive dashboard prototype developed using Embedded C and three PIC18F4580 microcontrollers connected through a Controller Area Network (CAN) bus. The project demonstrates distributed ECU communication, acquisition of simulated vehicle parameters, and real-time dashboard updates.
Project Overview
Modern vehicles use multiple Electronic Control Units (ECUs) to exchange information. This project models that architecture using two transmitting ECUs and a central dashboard ECU. Speed and engine RPM are simulated using potentiometers, while keypads control gear selection and turn indicators.
Features
- Vehicle speed monitoring (0–99 km/h).
- Gear selection, including neutral, forward gears, reverse and a simulated collision state.
- Engine RPM monitoring (0–6000 RPM).
- Left, right and OFF turn indicator control.
- CAN communication using standard 11-bit message identifiers.
- Local CLCD and seven-segment displays, plus a central CLCD dashboard.
- Timer0 interrupt-based indicator blinking.
- Modular Embedded C peripheral drivers.
System Architecture
```mermaid
flowchart LR
    A["ECU 1<br/>Speed & gear"]
    B["ECU 2<br/>RPM & indicators"]
    C["Shared CAN bus"]
    D["ECU 3<br/>Central dashboard"]
    A --> C
    B --> C
    C --> D
    D --> E["CLCD & indicator LEDs"]
```
ECU	Function	Interfaces
ECU 1	Reads and transmits speed and gear position	Potentiometer, ADC, matrix keypad, CLCD, CAN
ECU 2	Reads and transmits RPM and indicator status	Potentiometer, ADC, digital keypad, SSD, LEDs, Timer0, CAN
ECU 3	Receives CAN frames and displays vehicle information	CAN, CLCD, LEDs, Timer0
CAN Message IDs
ID (hex)	Parameter	Sender	Payload
0x10	Vehicle speed	ECU 1	2 ASCII digits
0x20	Gear position	ECU 1	2 ASCII characters
0x30	Engine RPM	ECU 2	4 ASCII digits
0x50	Indicator status	ECU 2	1 byte (0 = OFF, 1 = left, 2 = right)
The current firmware does not transmit or display engine temperature; ID 0x40 remains reserved in the headers.
Hardware Requirements
- Three PIC18F4580 development boards
- Compatible CAN transceivers, shared CAN bus wiring and termination
- Potentiometers
- Character LCDs (CLCD)
- Four-digit seven-segment display (SSD)
- Matrix keypad and digital keypad
- Indicator LEDs and suitable power supply
Software and Technologies
- Embedded C
- MPLAB X IDE
- MPLAB XC8 compiler
- CAN protocol
- ADC, GPIO, timers and interrupts
- Register-level peripheral programming
Working Principle
1. ECU 1 reads the speed potentiometer through the ADC and scales the value to 0–99 km/h. A matrix keypad selects the gear state.
2. ECU 2 reads the RPM potentiometer and scales the value to 0–6000 RPM. A digital keypad selects the turn indicator.
3. ECU 1 and ECU 2 display their local readings and periodically transmit their data with dedicated CAN message IDs.
4. ECU 3 receives the messages, identifies the payload using its CAN ID, and updates the corresponding CLCD field.
5. Timer0 interrupts control the blinking of the selected indicator LEDs.
Example dashboard output (illustrative):
SP GR RPM   IND
45 G3 3500  <-
Project Structure
CAN-Based-Automotive-Dashboard/
├── ECU1.X/
│   ├── main.c
│   ├── ecu1_sen.c / ecu1_sen.h
│   ├── adc.c / adc.h
│   ├── matrix_keypad.c / matric_keypad.h
│   ├── clcd.c / clcd.h
│   ├── can.c / can.h
│   └── msg_id.h
├── ECU2.X/
│   ├── ecu2_main.c
│   ├── ecu2_sensor.c / ecu2_sensor.h
│   ├── adc.c / adc.h
│   ├── digital_keypads.c / digital_keypads.h
│   ├── ssd.c / ssd.h
│   ├── timer.c / timer.h
│   ├── can.c / can.h
│   └── msg_id.h
├── ECU3.X/
│   ├── main.c
│   ├── message_handler.c / message_handler.h
│   ├── clcd.c / clcd.h
│   ├── can.c / can.h
│   ├── isr.c
│   ├── timer0.c / timer0.h
│   └── msg_id.h
└── README.md
Build and Run
1. Install MPLAB X IDE and the XC8 compiler.
2. Open each of the three MPLAB X projects separately.
3. Select the PIC18F4580 target and confirm the required clock and compiler settings.
4. Build each project and program the corresponding microcontroller using a compatible programmer.
5. Connect the CAN transceivers to the shared bus with appropriate termination, matching CAN bit timing and a common ground.
6. Power the boards and vary the potentiometers and keypad inputs.
7. Observe the speed, gear, RPM and turn indicator updates on the central dashboard.
Learning Outcomes
- Understanding distributed automotive ECU architecture.
- Implementing CAN initialization, transmission and reception.
- Working with ADC-based input scaling, keypads, CLCD and SSD.
- Developing interrupt-driven functionality using Timer0.
- Organizing firmware with modular source and header files.
- Debugging CAN communication and embedded peripherals.
Future Enhancements
- Engine temperature monitoring.
- CAN bus error and timeout reporting.
- Fault alerts and diagnostic data.
- Integration with actual vehicle sensors in a suitable test environment.
Author
Lithin Ladi
Embedded Systems Engineering | Embedded C | PIC Microcontrollers | CAN Protocol

Academic project developed as part of embedded systems training at Emertxe.
Educational prototype using simulated sensor inputs; not validated for use in a production vehicle.
