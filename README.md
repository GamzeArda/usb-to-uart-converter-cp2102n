# USB-to-UART Converter PCB – CP2102N

This is a USB-to-UART converter PCB design using **KiCad 10** as a learning project. 
<br>The board has **CP2102N** USB-to-UART bridge IC to convert USB communication into UART, allowing a computer to communicate with microcontrollers and other embedded devices.

<br>

![3D render of the USB-to-UART Converter PCB](images/pcb-3d.png)


<p align="center">
  <em>3D visualization of the PCB generated using KiCad's 3D Viewer.</em>
</p>

<br>

## Project overview

The main purpose of this project is to design a USB-to-UART converter using a USB Type-C connector and the CP2102N bridge IC.

The CP2102N converts the USB data into UART signals, and our microcontrollers or any embedded devices receives the message through its UART RX pin.

When the device sends a response, the CP2102N converts the UART data back into USB communication so our computer can display it.<br>
<br> It also provides a 3.3V output through the CP2102N's internal voltage regulator.

And the design includes USB Type-C connections, ESD protection, filtering capacitors, and a 4-pin UART header for connecting external devices.

<br>

## Design previews

### Schematic


![Complete USB-to-UART schematic](images/schematic.png)

[Open the schematic PDF](images/usb-to-uart-converter.pdf)

<br>

The schematic consists of 4 section :

1. **USB Type-C input** <br> USB connection, VBUS, CC1 and CC2 pull-down resistors, and duplicated D+ and D− connections.
2. **USB protection** <br> SP0503BAHT ESD protection component connected to the USB data lines.
3. **USB-to-UART conversion** <br> CP2102N IC, filtering capacitors, and reset pull-up resistor.
4. **UART output** <br> Four-pin header providing GND, TXD, RXD, and 3.3V output connections.

<br>

### PCB layout

The PCB was designed as a two-layer board. <br> I carefully arranged the components to create a logical layout, placing the USB connector, ESD protection circuit, CP2102N, and UART header in suitable positions.

![USB-to-UART PCB layout](images/pcb-layout.png)

## Main features

- USB Type-C connector for computer connection.
- CP2102N USB-to-UART translator.
- UART serial communication through TXD and RXD.
- 3.3V output from the CP2102N internal voltage regulator.
- SP0503BAHT ESD protection for USB data lines.
- 5.1 kΩ pull-down resistors for USB Type-C CC1 and CC2.
- 1 kΩ pull-up resistor for the CP2102N reset pin.
- Filtering and decoupling capacitors for the power supply.
- Four-pin UART output header.

<br>

## Key components

Here are the main components and their values that i used in this project:

| Component | Value / Part |
|---|---|
| USB-to-UART Bridge IC (U1) | CP2102N-Axx-xQFN20 |
| USB Connector (J1) | GCT USB4105 |
| ESD Protection (D1) | SP0503BAHT |
| CC Pull-down Resistors (R1, R2) | 5.1 kΩ |
| Reset Pull-up Resistor (R3) | 1 kΩ |
| Capacitor (C1) | 4.7 µF |
| Capacitor (C2) | 100 nF |
| Capacitor (C3) | 4.7 µF |
| Capacitor (C4) | 100 nF |
| UART Connector (J2) | 1x4 Pin Header |

<br>

## UART connector pinout

The 4-pin header provides the following connections for an external device:

| Pin | Signal | Description |
|---|---|---|
| 1 | GND | Ground |
| 2 | TXD | UART transmit |
| 3 | RXD | UART receive |
| 4 | VDD | 3.3V output |

**Note:** TXD connects to the RX pin of the external device, while RXD connects to its TX pin. The 3.3V output is intended for low-current applications and should not be used to power an entire development board without checking the available current.

<br>

## Design workflow

1. Carefully looked at the CP2102N datasheet and applied to the schematic in KiCad.
2. Connected the USB Type-C pins and CP2102N according to their functions.
3. Added the ESD protection circuit and power filtering capacitors.
4. Assigned footprints to the schematic symbols.
5. Arranged components and defined the board outline.
6. Routed the PCB tracks and added GND copper zones.
7. Ran the Electrical Rules Checker (ERC).
8. Ran the Design Rules Checker (DRC).
9. Reviewed the board in KiCad's 3D Viewer.

<br>

**Note :** 
During the DRC check, i had an error that says four hole-clearance violations were found around the USB Type-C connector. The measured copper-to-hole clearance was **0.1944 mm**, while the general project requirement is **0.25 mm**.

The original connector footprint was kept unchanged to preserve its mechanical geometry. These clearances have not yet been verified against a PCB manufacturer's manufacturing requirements.

The PCB is currently a design prototype and has not been manufactured or hardware-tested.

<br>

## Repository contents

```text
usb-to-uart-converter/
├── datasheet/
│   ├── CP2102N-datasheet.PDF
├── hardware/
│   ├── usb-to-uart-converter.kicad_pro
│   ├── usb-to-uart-converter.kicad_sch
│   └── usb-to-uart-converter.kicad_pcb
├── images/
│   ├── pcb-3d.png
│   ├── pcb-layout.png
│   ├── schematic.png
│   └── usb-to-uart-converter.pdf
└── .gitignore
└── README.md
```

<br>

## Learning outcomes

Through this project, I gained practical experience with:

- USB Type-C connector pin configurations.
- USB-to-UART communication and the CP2102N.
- ESD protection usage for USB data lines.
- Power supply filtering and decoupling capacitors.
- Component footprint selection and datasheet reading.
- Ground copper zones and PCB design rules.


This project helped me improve my understanding of USB-to-UART conversion and the process of turning an electronic schematic into a PCB layout.

<br>

## License

No license.