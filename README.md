# Embedded Power Supply Design

**Shuhuai Xu | Independent Electrical Engineering Project | December 2026**

## Project Overview

Designed and simulated an LT8610-based synchronous buck converter in LTspice to convert a 6–8.4 V battery input into a stable 3.3 V supply rail.

The project focuses on component selection, datasheet interpretation, circuit simulation, and performance evaluation under realistic operating conditions.

## Design Specifications

| Parameter | Specification |
|---|---|
| Voltage Regulator | LT8610 |
| Input Voltage | 6–8.4 V |
| Target Output Voltage | 3.3 V |
| Switching Frequency | 700 kHz |
| Nominal Load | 500 mA |
| Transient Load | 1 A |
| Output Voltage Tolerance | ±5% |

## Circuit Schematic

*Schematic to be added.*

## Component Selection

| Component | Selected Value |
|---|---|
| Inductor | 4.7 µH |
| Input Capacitor | 10 µF nominal, 8.2 µF effective |
| Output Capacitor | 47 µF nominal, 28 µF effective |
| Feedback Resistors | 1 MΩ / 412 kΩ |
| Frequency-Setting Resistor | 60.4 kΩ |

Component selection accounted for capacitor DC bias derating, equivalent series resistance (ESR), and inductor winding resistance (DCR).

## Simulation and Testing

- Input voltage sweep from 6 V to 8.4 V
- Output voltage and inductor current ripple analysis
- Load transient testing from 500 mA to 1 A
- Voltage undershoot, overshoot, and recovery time analysis
- Power loss and efficiency calculations
- Reduced inductance and capacitance tolerance testing
- Battery internal resistance modeling

## Final Simulation Results

Results with nominal component values, modeled parasitics, and an assumed 0.1 Ω battery resistance:

| Measurement | 6 V | 7.4 V | 8.4 V |
|---|---:|---:|---:|
| Average Output Voltage | 3.327 V | 3.327 V | 3.327 V |
| Output Voltage Ripple | 3.19 mV | 3.96 mV | 4.48 mV |
| Converter Efficiency | 95.87% | 95.81% | 95.72% |
| Converter Power Loss | 72.31 mW | 73.39 mW | 75.05 mW |

## Conclusion

The simulated converter maintained output regulation within ±5% of the 3.3 V target during the tested operating conditions. This project strengthened my understanding of switching regulators, component non-idealities, and circuit performance validation using LTspice.

The results are simulation-based and have not been independently verified on physical hardware.

## References

- [LT8610 Datasheet — Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/lt8610.pdf)
- Analog Devices LT8610 reference circuit, adapted for this project.
