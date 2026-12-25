# Buck Converter – 5 V to 1 V

A synchronous buck converter designed in KiCad as part of **IELS2031 – Elektronikkonstruksjon** at NTNU. The project was carried out by a two-person team. **Revision 1 was designed by Temmam Altaie, while Revision 2 was designed by Mathias Espelund Ekse.**

The converter steps a 5 V input down to a regulated 1 V output. The design is based on the LTC3807 controller and an external MOSFET switching stage. Testing of the earlier design revealed a connection issue in the switching stage, which was addressed in Mathias's Revision 2.

## Results

- **Input voltage:** 5 V
- **Output voltage:** 1 V
- **Maximum tested load current:** 2 A
- **Measured output ripple:** within ±30 mV
- **Peak measured efficiency:** 85%
- **PCB revision:** Rev 2

The values above are measured project results and depend on the test conditions and setup.

## Assembled PCB

![Assembled buck converter PCB, revision 2](images/pcb_rev2.png)

## PCB design

The following renders show the component placement and routing on both sides of the board.

| Front side | Back side |
|:---:|:---:|
| ![Front side 3D render](images/Front3D.jpg) | ![Back side 3D render](images/Back3D.jpg) |

### PCB layout

| Front copper and zones | Back copper and routing |
|:---:|:---:|
| ![Front PCB layout](images/Front.jpg) | ![Back PCB layout](images/Back.jpg) |

## Schematic

The schematic includes the input and output sections, LTC3807 control circuitry, and the external MOSFET switching stage.

![Buck converter schematic](images/Schematics.jpg)

## Repository contents

- `IELS2031_Buck-Converter_T_M.kicad_pro` – KiCad project settings
- `IELS2031_Buck-Converter_T_M.kicad_sch` – circuit schematic
- `IELS2031_Buck-Converter_T_M.kicad_pcb` – PCB layout
- `footprints/` – project-specific footprints
- `Buck.pretty/` – project-specific footprint library
- `images/` – PCB photographs, renders, layouts and schematic image
- `production/` – production-related output files

Open the `.kicad_pro` file in KiCad to explore the project. Project-specific libraries may need to be added or configured in KiCad if they are not already available on your system.

## Tools and technologies

- **KiCad** – schematic capture and PCB layout
- **LTspice** – circuit simulation
- **LTC3807** – synchronous buck controller
- PCB layout, component placement, routing and hardware debugging

## Design contributions

- **Revision 1 – Temmam Altaie:** Original buck converter design.
- **Revision 2 – Mathias Espelund Ekse:** Subsequent PCB revision, addressing the switching-stage connection issue identified during testing.

Both contributors were part of the two-person course project.
