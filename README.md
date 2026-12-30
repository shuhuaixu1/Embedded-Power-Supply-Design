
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
