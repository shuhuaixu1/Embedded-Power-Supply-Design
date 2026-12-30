## Circuit Schematic

![Final Circuit Schematic](images/final_schematic.png)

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
