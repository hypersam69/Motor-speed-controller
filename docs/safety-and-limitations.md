# Safety and limitations

This circuit switches motor current. Motors present high inrush and stall current, inductive voltage transients, rotating mechanical hazards, and hot components. Work on an insulated bench, use eye protection, and keep hands clear of the motor and wiring while energized.

- Use a current-limited bench supply for initial tests.
- Add an external fuse near the 24 V source; choose its rating from verified wire and motor data.
- Never change wiring while the capacitor bank is charged. Discharge capacitors safely before handling the board.
- Observe polarity on all electrolytic capacitors and DC supply connections.
- Do not rely on nominal motor current; design around the worst credible stall/fault current.
- Provide insulation, strain relief, enclosure, and ventilation appropriate to the final use.
- Do not use this board as-is for safety-critical, life-support, or unattended hazardous applications.

The supplied documentation is insufficient to prove compliance with electrical, thermal, EMC, creepage/clearance, or product-safety standards.
