
# Embedded Power Supply Design

**Shuhuai Xu | Independent Electrical Engineering Project | December 2026**

## Project Overview

Designed and simulated an LT8610-based synchronous buck converter in LTspice to convert a 6–8.4 V battery input into a stable 3.3 V supply rail.

This project explores power electronics, component selection, circuit simulation, and performance evaluation under non-ideal operating conditions.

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
- L = (3.3 + 0.15) / 700,000
- **Calculated inductance: 4.93 µH**

A standard 4.7 µH shielded power inductor was selected.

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
