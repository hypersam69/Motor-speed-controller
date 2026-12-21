# Bill of materials

This BOM transcribes the values and reference designators visible in the supplied schematic and PCB layout. It is intentionally conservative: ratings and the exact manufacturer ordering codes are marked `CONFIRM` whenever the supplied drawings do not establish them.

| Refs | Qty | Value / part | Package or footprint | Notes |
| --- | ---: | --- | --- | --- |
| U1 | 1 | LM7812 | TO-220 | 12 V linear regulator; check thermal dissipation from 24 V input. |
| U2 | 1 | NE555 | DIP-8 | PWM oscillator. |
| Q1 | 1 | `IRZ44N` | TO-220 | Marking exactly as supplied; confirm the complete part number before purchase. |
| D1 | 1 | 1N5822 | Axial THT | Motor flyback diode; verify current and voltage headroom. |
| D2 | 1 | 5 mm LED | THT LED | Red in schematic. |
| D3, D4 | 2 | 1N4148 | DO-35 axial | PWM timing steering diodes. |
| R1, R5 | 2 | 1 kOhm | Axial THT | 1/4 W suggested pending review. |
| R2 | 1 | 100 Ohm | Axial THT | MOSFET gate resistor. |
| R3 | 1 | 10 Ohm | Axial THT | Text is transcribed from drawing; verify against EDA source. |
| R4 | 1 | 10 kOhm | Axial THT | MOSFET gate pull-down. |
| R6 | 1 | 10 kOhm potentiometer | THT control | Confirm taper, shaft, and mounting. |
| C1, C4, C5 | 3 | 10 nF | Radial THT | Use 50 V or higher recommended. |
| C2, C3 | 2 | 10 uF | Radial electrolytic | Check polarity and voltage rating. |
| C6-C9 | 4 | 1000 uF | Large radial electrolytic | Use 35 V or higher recommended for the 24 V rail. |
| J1 | 1 | `CONN_U23.5MM` | 2-position, 3.5 mm inferred | Motor connector; validate current rating. |
| PWR-IN | 1 | 24 V input connection | Unreferenced pads/terminal | Select a fused, current-rated input termination. |

The machine-readable version is [BOM.csv](BOM.csv). `PWR-IN` is an externally selected item, not a reference designator shown on the schematic.
