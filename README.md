# DIY SpO₂ Monitor

An individual PCB-design project created in **KiCad 10.0** to learn and practise the complete workflow of designing a basic pulse-oximeter board from scratch. The work focused on schematic capture, component selection, custom symbol/footprint work, component placement and two-layer PCB routing.

> **Project status:** PCB design only. The board has not been manufactured, assembled or functionally tested. No firmware or software was developed as part of this project. The design should therefore be treated as an educational hardware-design exercise, not as a working pulse oximeter or a medical device.

## Project overview

The proposed design brings together an Arduino Nano, a MAX30102 pulse-oximeter sensor module, an SSD1306 OLED display module, three user-input push buttons and an LED indicator. The schematic and PCB were created in KiCad, including custom footprints for the MAX30102 and SSD1306 modules.

The intended concept is for the MAX30102 module to provide optical pulse/oxygen-saturation sensing data, with the Arduino Nano acting as the controller and the SSD1306 module serving as the display. 

## Design specifications

| Parameter | Design detail |
|---|---|
| EDA tool | KiCad 10.0 (project files generated with KiCad 10.0.3) |
| Project type | Individual PCB design project |
| Intended application | Basic SpO₂ / pulse-oximeter concept |
| Microcontroller module | Arduino Nano |
| Sensor module | MAX30102 breakout module |
| Display module | SSD1306 OLED breakout module |
| User controls | MENU, UP and DOWN push buttons |
| Indicator | LED labelled ALARM |
| Resistors | 1 kΩ (as specified in the design notes) |
| Capacitors | 100 nF (as specified in the design notes) |
| Intended copper routing | Two layers: front and back |
| PCB outline dimensions | Approximately **82 × 51 mm**, measured from the PCB/Gerber design data |
| MAX30102 module footprint | 14 × 14 mm; 2.54 mm pin pitch (design specification) |
| SSD1306 module footprint | 28 × 28 mm; 2.54 mm pin pitch (design specification) |


## Design workflow

1. **Component selection** – selected the Arduino Nano, MAX30102 module, SSD1306 display module, push buttons, resistors, capacitors, and indicator LED for the proposed circuit.
2. **Schematic capture** – created the circuit schematic in KiCad.
3. **Custom symbol/footprint work** – used the KiCad symbol and footprint editors for the module representations; custom MAX30102 and SSD1306 footprints are included in the project folder.
4. **PCB layout** – transferred the design to the PCB editor, arranged the components and routed the board using the front and back copper layers.
5. **3D inspection and manufacturing export** – reviewed the PCB in KiCad's 3D viewer and exported the supplied Gerber files.

## PCB preview
<img width="725" height="495" alt="image" src="https://github.com/user-attachments/assets/6730a27b-ee5a-4bde-9be2-05206a7fdfd7" />

![3D render of the DIY SpO₂ Monitor PCB]

## Repository contents

```text
DIY-SpO2-Monitor/
├── README.md
├── Hardware/
│   └── KiCad_Project/
│       ├── Practise.kicad_pro
│       ├── Practise.kicad_sch
│       ├── Practise.kicad_pcb
│       ├── fp-lib-table
│       ├── New.pretty/
│           ├── MAX30102_MODULE.kicad_mod
│           └── SSD1306_MODULE.kicad_mod
│       
├── Manufacturing/
│   ├── Gerber/
│   └── Drill/
└── Images/
    └── PCB_3D_Render.webp
```

- **Hardware/KiCad_Project/** contains the editable KiCad project, schematic, PCB layout, and custom module footprints.
- **Manufacturing/Gerber/** contains the Gerber exports supplied with the project, including copper, solder-mask, silkscreen, paste, edge/profile, and job files.
- **Manufacturing/Drill/** contains the supplied plated-through-hole drill data.
- **Images/** contains the 3D PCB preview.

## Manufacturing-file note

The Gerber files are included **as originally exported** for documentation and archival purposes. The PCB was intended as a two-copper-layer design, but the supplied Gerber job file records a four-layer stack and includes inner-copper output files. These exports have deliberately not been regenerated or corrected. Since the board is not intended for fabrication, treat the manufacturing folder as a record of the original export—not as a verified, fabrication-ready release. Review the layer setup and regenerate manufacturing outputs if the design is ever taken forward for fabrication.

## Scope and limitations

- The project demonstrates a KiCad schematic-to-PCB design workflow.
- Custom MAX30102 and SSD1306 module footprints were created for the selected module dimensions and pin arrangement.
- The PCB has not been fabricated or assembled.
- No firmware, embedded code, or display software was developed.
- Sensor communication, SpO₂ calculation, heart-rate measurement, alarm behaviour, and display operation have not been tested or validated.
- No accuracy, safety, or medical-performance claims are made.

## Tools used

- **KiCad 10.0** – schematic capture, symbol/footprint editing, PCB layout, 3D viewing, and Gerber export.

## Future scope

If the project is continued, possible next steps include reviewing the layer stack and design rules, validating the schematic and PCB with electrical/design-rule checks, fabricating and assembling a prototype, developing firmware for the sensor and display and testing the resulting measurements against appropriate reference equipment.

## Disclaimer

This repository documents an educational PCB-design exercise only. It is not a clinically validated pulse oximeter, is not intended for diagnosis or patient monitoring, and must not be relied upon for medical decisions.

