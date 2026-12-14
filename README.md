# Variable-DC-Power-Supply-Using-TL494-PWM-Controller

A bench-style variable DC power supply built around a discrete buck converter.
The output is adjustable from roughly 0 to 35 V using a single potentiometer,
with closed-loop voltage regulation. This was developed as a B.Tech EEE
academic project.

## Overview

- **Mains stage:** 230 V AC → 12-0-12 V 2 A transformer → GBU4J bridge
  rectifier → ~15,000 µF bulk capacitor, giving a ~43-44 V DC bus
- **Control:** TL494 PWM controller (RT = 10 kΩ, CT = 1 nF). The error
  amplifier compares a divided-down output voltage (100 kΩ / 20 kΩ) against an
  adjustable reference taken from the 5 V REF pin through a 10 kΩ pot
- **Gate drive:** IR2110 high/low-side driver with a bootstrap supply for the
  high-side switch
- **Power stage:** IRF540N switching MOSFET, UF5408 freewheeling diode, 220 µH
  inductor, 470 µF + 100 nF output filtering, and an RC snubber (10 Ω + 1 nF)
  across the diode
- **Auxiliary supply:** LM2576HVT regulated 12 V rail for the control ICs

## How it works

The TL494 generates a fixed-frequency PWM signal whose duty cycle is set by the
feedback loop. The IR2110 drives the MOSFET, and the inductor/diode/capacitor
network averages the switched waveform into a smooth DC output. Turning the pot
shifts the reference voltage and therefore the regulated output.

## Repository contents

- Schematic
- Spice Simulation
- Photos
