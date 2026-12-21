# 24 V PWM DC Motor Speed Controller

Documented hardware repository for a through-hole PWM controller built around an NE555 timer, an LM7812 regulator, and a low-side N-channel MOSFET. The supplied exports describe a nominal 24 V controller and label the PWM frequency as 20 kHz.

## What is included

- Original schematic and PCB PDF exports, kept unchanged under `assets/source-pdf/`.
- PCB layout, routing, and fabricated-board reference images under `assets/reference-images/`.
- A source-traceable bill of materials in CSV and Markdown formats.
- Assembly, operating, and design-review notes, including the limits of the available source material.

## Design summary

| Function | Implemented element |
| --- | --- |
| Input | 24 V DC (`VCC24V` and `GND` pads) |
| Logic supply | LM7812 linear regulator |
| PWM generator | NE555, labeled 20 kHz |
| Speed adjustment | 10 kOhm potentiometer (R6) |
| Power switch | Low-side N-channel MOSFET, labeled `IRZ44N` |
| Motor output | J1, 2-position 3.5 mm connector label |
| Flyback path | D1, 1N5822 Schottky diode |
| Bulk storage | C6-C9, 4 x 1000 uF |
| Board outline | 75.0 x 75.0 mm (from supplied PCB reference) |

## Repository layout

```text
assets/
  source-pdf/          Original PDF exports (do not edit)
  reference-images/    Original layout and board photos
docs/                  Assembly, safety, and review notes
hardware/bom/          Source-traceable BOM in CSV and Markdown
```

## Important status

This repository preserves and documents exported design evidence. It does **not** contain editable EDA source, Gerbers, drill files, netlists, or a verified pick-and-place file. It is therefore not sufficient on its own to order an exact reproduction from a PCB fabricator. See [design-review.md](docs/design-review.md) before powering or manufacturing the design.

## Quick start

1. Review [hardware/bom/BOM.md](hardware/bom/BOM.md) and resolve every `CONFIRM` item.
2. Check the intended motor stall current against the MOSFET, diode, connector, copper width, capacitor ripple current, and external fuse.
3. Assemble with a current-limited 24 V bench supply and no motor connected first.
4. Verify the regulated rail and PWM output before attaching a motor.
5. Add an appropriately rated external fuse close to the power source.

## Electrical and safety notice

This is a motor-power circuit. A stalled motor can draw several times its running current, and the supplied material does not establish a safe current rating. Treat all component ratings, thermal requirements, wiring gauge, connector rating, and fuse selection as engineering items to verify for the target motor. Do not use this design for safety-critical equipment without a complete review and validation plan.

## Provenance

All raw files were supplied with this project. Their original filenames are preserved in `assets/`; the SHA-256 values are recorded in [asset-manifest.md](docs/asset-manifest.md).
