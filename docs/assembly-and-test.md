# Assembly and test procedure

## Before assembly

- Read [safety-and-limitations.md](safety-and-limitations.md) and resolve the BOM confirmation items.
- Inspect the bare board for opens, bridges, lifted pads, and correct drilling.
- Confirm the polarities of D1-D4, D2, C2, C3, and C6-C9 from the schematic and actual PCB markings.
- Confirm the pinouts of the LM7812, NE555, potentiometer, and the selected MOSFET. Do not assume a substitute uses the same pin order.

## Recommended build order

1. Fit low-profile passive parts: R1-R5 and C1, C4, C5.
2. Fit D3 and D4, then D1 and D2, checking band/LED polarity.
3. Fit an IC socket for U2, then fit U1 and Q1. Keep U2 out until supply checks pass.
4. Fit C2, C3, and C6-C9, observing polarity and lead spacing.
5. Fit R6, J1, and the selected power-input termination.
6. Inspect all joints, clean flux residue if needed, and confirm no short exists from `VCC24V` to `GND`.

## Bring-up without a motor

1. Set a current-limited 24 V bench supply to a low current limit. Leave the motor disconnected.
2. Connect supply positive to `VCC24V` and negative to `GND`. Include a fuse in the positive lead.
3. Measure U1 output against ground. It should be the regulated 12 V rail before inserting the NE555.
4. Fit U2 and inspect its output with an oscilloscope while rotating R6. Confirm approximately 20 kHz PWM and changing duty cycle.
5. Verify Q1 gate and drain waveforms before attaching a motor.
6. Attach the intended motor only after confirming the motor's stall current, fuse, connector, diode, MOSFET, and wiring are appropriately rated.

## Acceptance record

For each assembled unit, record input voltage, no-load input current, regulated-rail voltage, PWM frequency range, duty-cycle range, motor running current, motor stall-current estimate, and the temperatures of U1, Q1, D1, and the bulk capacitors.
