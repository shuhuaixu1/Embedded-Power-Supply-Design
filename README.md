
# Embedded Power Supply Design

**Shuhuai Xu | Independent Electrical Engineering Project | December 2026**

## Project Overview

Designed and simulated an LT8610-based synchronous buck converter in LTspice to convert a 6–8.4 V battery input into a stable 3.3 V supply rail.

This project explores power electronics, component selection, circuit simulation, and performance evaluation under non-ideal operating conditions.

### Key Results

- **95.7–95.9%** simulated conversion efficiency
- **4.48 mV** maximum nominal-load output ripple
- **3.327 V** regulated average output from a 6–8.4 V battery
- **±5%** voltage regulation maintained during tested load transients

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

![Final Circuit Schematic](images/final_schematic.png)

*Figure 1. Final LT8610 buck converter schematic, adapted from the Analog Devices reference circuit.*

## Component Selection

### Main Power Components


| Component | Part Number | Nominal | Simulated | Series Resistance |
|---|---|---|---|---|
| L1 - Inductor | [Coilcraft XAL4030-472MEC](https://www.coilcraft.com/en-us/products/power/shielded-inductors/molded-inductor/xal/xal40xx/xal4030-472/) | 4.7 µH | 4.7 µH | 44.1 mΩ |
| C6 - Input Capacitor | [TDK C3216X7R1H106K160AC](https://product.tdk.com/info/en/documents/chara_sheet/C3216X7R1H106K160AC.pdf) | 10 µF | 8.2 µF | 1.5 mΩ |
| C4 - Output Capacitor | [Taiyo Yuden MSASL32MSB7476MPNB25](https://ds.yuden.co.jp/TYCOMPAS/eu/detail?pn=MSASL32MSB7476MPNB25&u=M) | 47 µF | 28 µF | 3.5 mΩ |


Effective capacitance and series resistance were estimated using manufacturer characteristic curves. Inductor DCR was modeled using the maximum specified resistance at 25°C.

### Supporting Components

| Component | Value | Function |
|---|---:|---|
| R1 | 60.4 kΩ | Switching frequency |
| R2 | 1 MΩ | Upper feedback resistor |
| R3 | 412 kΩ | Lower feedback resistor |
| C1 | 1 nF | Soft-start capacitor |
| C2 | 1 µF | Internal supply bypass |
| C3 | 100 nF | Bootstrap capacitor |
| C5 | 4.7 pF | Phase-lead capacitor |

### Simulation Test Components

| Component | Value | Function |
|---|---:|---|
| R4 | 0.1 Ω | Battery internal resistance model |
| Rload | 6.6 Ω | Nominal 500 mA load |
| I1 | 500 mA pulse | Additional transient load |



## Engineering Calculations

### 1. Duty Cycle

For an ideal buck converter:

**D = Vout / Vin**

- At 6 V: D = 3.3 / 6 = 55.0%
- At 8.4 V: D = 3.3 / 8.4 = 39.3%

The theoretical duty cycle decreases as input voltage increases.

### 2. Feedback Resistor Network

The LT8610 has a feedback reference voltage of 0.970 V.

**Vout = Vref × (1 + R2/R3)**

- Vout = 0.970 × (1 + 1000/412)
- **Calculated output: 3.324 V**

This closely matches the simulated average output of 3.327 V.

### 3. Inductor Selection

Using the LT8610 datasheet's initial inductance selection equation:

**L = (Vout + Vsw) / fsw**

- Switching frequency: 700 kHz
- Estimated switch voltage drop: 0.15 V
- L = (3.3 + 0.15) / 0.7 = 4.93 µH

The selected inductor has a typical saturation current of 4.6 A and an RMS current rating of 3.9 A for a 20°C temperature rise. The maximum simulated transient current of 1.71 A remains below its saturation current rating.

### 4. Capacitor DC Bias Derating

Ceramic capacitors lose effective capacitance under applied DC voltage.

**Ceff = Cnominal × (1 − derating fraction)**

| Capacitor | Nominal | Estimated Loss | Effective |
|---|---:|---:|---:|
| Input | 10 µF | 18% | 8.2 µF |
| Output | 47 µF | 40.4% | 28 µF |

These estimated effective capacitances were used in the LTspice simulation.

### 5. Power Conversion Efficiency

**Efficiency = (Pout / Pin) × 100%**

At a 6 V battery voltage:

- Converter input power: 1.74925 W
- Output power: 1.67694 W
- **Simulated efficiency: 95.87%**

This excludes battery internal resistance losses.

### 6. Battery Internal Resistance

Using Ohm's law:

**Vdrop = Iin × Rbattery**

At a 6 V battery voltage:

- Average input current: 0.29304 A
- Assumed battery internal resistance: 0.1 Ω
- Vdrop = 0.29304 × 0.1 = 0.02930 V
- **Voltage drop: 29.30 mV**

This agrees with the simulated voltage drop across the battery resistance model.
## Simulation Results
### Test Methodology

- Total simulation duration: 4 ms
- Battery voltage sweep: 6 V, 7.4 V, and 8.4 V
- Nominal load resistance: 6.6 Ω
- Additional transient load: 500 mA
- Load transient applied from approximately 1 ms to 2 ms
- Load transition rise and fall times: 1 µs
- Steady-state measurements collected from 3 ms to 4 ms
All simulations were performed at battery voltages of 6 V, 7.4 V, and 8.4 V, with a nominal 500 mA load and a 1 A transient load.

### 1. Startup Response

![Startup Response](images/startup.png)

The converter reaches its steady-state output of approximately 3.327 V within 500 µs, demonstrating controlled soft-start behavior.

### 2. Output Voltage Ripple

![Output Voltage Ripple](images/output_ripple.png)

The output voltage ripple remains below 5 mV peak-to-peak across all three input voltages under nominal load conditions.

### 3. Load Transient — Undershoot

![Load Undershoot](images/load_undershoot.png)

A load increase from 500 mA to 1 A produces a maximum voltage drop of approximately 65 mV before the converter recovers.

### 4. Load Transient — Overshoot

![Load Overshoot](images/load_overshoot.png)

A load decrease from 1 A to 500 mA produces a maximum voltage overshoot of approximately 66 mV.

### 5. Inductor Current Ripple

![Inductor Current Ripple](images/inductor_ripple.png)

The inductor exhibits triangular current waveforms consistent with the 700 kHz switching frequency. The maximum simulated inductor current during the load transient is approximately 1.68 A.

## Performance Summary

| Parameter | 6 V | 7.4 V | 8.4 V |
|---|---:|---:|---:|
| Average Output Voltage | 3.327 V | 3.327 V | 3.327 V |
| Output Ripple | 3.19 mV | 3.96 mV | 4.48 mV |
| Minimum Transient Voltage | 3.263 V | 3.262 V | 3.262 V |
| Maximum Transient Voltage | 3.392 V | 3.392 V | 3.392 V |
| Conversion Efficiency | 95.87% | 95.81% | 95.72% |
| Converter Power Loss | 72.31 mW | 73.39 mW | 75.05 mW |
| Peak Transient Inductor Current | 1.462 A | 1.622 A | 1.682 A |
| Input Voltage Ripple | 24.60 mV | 25.03 mV | 24.45 mV |
| Battery Resistance Voltage Drop | 29.30 mV | 23.74 mV | 20.91 mV |

Efficiency and converter power loss were calculated at nominal load, excluding losses through the modeled battery internal resistance.

All results are simulation-based and have not been experimentally validated.
## Component Tolerance Analysis

A reduced-component tolerance test was performed to evaluate the converter's performance under less favorable component conditions.

| Component | Baseline Value | Reduced Value |
|---|---:|---:|
| Inductor (L1) | 4.7 µH | 3.76 µH |
| Effective Output Capacitance (C4) | 28 µF | 22.4 µF |

### Simulation Results

| Parameter | 6 V | 7.4 V | 8.4 V |
|---|---:|---:|---:|
| Output Voltage Ripple | 4.86 mV | 6.03 mV | 6.69 mV |
| Conversion Efficiency | 95.84% | 95.63% | 95.63% |
| Peak Transient Inductor Current | 1.62 A | 1.70 A | 1.71 A |

The output voltage remained between 3.257 V and 3.398 V during the tested load transients, satisfying the ±5% voltage regulation target of 3.135–3.465 V.

This test was conducted before introducing the battery internal resistance model and represents a selected reduced-component tolerance case rather than a comprehensive worst-case analysis.
## Conclusion

The LT8610 synchronous buck converter successfully regulated a 6–8.4 V battery input to approximately 3.327 V in LTspice.

Key achievements include:

- Conversion efficiency of 95.7–95.9% at nominal load.
- Steady-state output voltage ripple below 5 mV.
- Output voltage maintained within ±5% during 500 mA to 1 A load transients.
- Realistic component modeling incorporating capacitor DC bias derating, ESR, inductor DCR, and battery internal resistance.
- Evaluation of reduced-component tolerance conditions.

## Limitations and Future Improvements

- Results are based on simulation rather than physical hardware testing.
- Component parasitics and battery characteristics were modeled using simplified estimates.
- Comprehensive temperature and component tolerance analysis has not been performed.
- Future work could include PCB design in KiCad, hardware prototyping, thermal evaluation, and experimental verification using an oscilloscope.

## Skills Developed

- DC-DC power converter design
- LTspice transient simulation
- Datasheet interpretation and component selection
- Power efficiency and loss analysis
- Voltage regulation and load transient analysis
- Non-ideal component modeling
- Engineering documentation
## References

- [Analog Devices LT8610 Datasheet and Reference Circuit](https://www.analog.com/en/products/lt8610.html)
- Manufacturer datasheets and characteristic curves linked in the Component Selection section.

## Design Attribution

This project was adapted from the original Linear Technology (now Analog Devices) LT8610 demonstration circuit in LTspice.

My independent contributions include adapting the circuit for a 6–8.4 V battery input, selecting components, modeling non-ideal characteristics, performing simulation tests, and analyzing converter performance.
