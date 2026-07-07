# Pelliconi Charge Pump Design using Cadence Virtuoso

## Overview
This project presents the design and simulation of a **4-stage Pelliconi Charge Pump** implemented in **180 nm CMOS technology** using **Cadence Virtuoso**. The objective was to achieve voltage boosting from a low input supply while evaluating the circuit's power conversion efficiency under different loading conditions.

## Features
- 4-stage Pelliconi Charge Pump architecture
- Non-Overlapping Clock Generator (NOCG) implemented through a master-slave D flipflop
- Load sweep analysis from **1 kΩ to 10 MΩ**
- Power conversion efficiency analysis
- Output voltage and output power characterization

---

## Design Specifications

| Parameter | Value |
|-----------|-------|
| Technology | 180 nm CMOS |
| Input Voltage | 1 V |
| Charge Pump Stages | 4 |
| Clock Frequency | 2.5 MHz |
| NOCG Duty Cycle | 50% |
| PMOS Width | 20 μm |
| NMOS Width | 10 μm |
| Flying Capacitor | 80 pF |
| Load Capacitor | 1 nF |

---

## Performance Analysis

The charge pump was characterized over a wide range of load resistances.

The following parameters were evaluated:

- Output Voltage (Vout)
- Output Power (Pout)
- Total Input Power (Pin)
- Power Conversion Efficiency (PCE)

### Key Results

- Input Supply: **1 V**
- No-load Output Voltage: **3.9 V**
- Maximum Efficiency: **52.79%**
- Optimum Load Resistance: **750 kΩ**
- Operating Frequency of NOCG: **2.5 MHz**

---

The Excel sheet contains:
- Load Resistance
- Output Voltage
- Input Power
- Output Power
- Efficiency
- Individual power consumed by the Pelliconi charge pump, NOCG, buffer inverters, and capacitor driver.

---

## Simulation Environment

- Cadence Virtuoso
- 180 nm CMOS Technology

---

## References

This implementation is based on the following research paper:

**Paper Link:** *[https://drive.google.com/file/d/1RmcR4gJkuJfbb6MipaK4znmzVKXFgXZx/view?usp=sharing]*

The only difference between the reference topology and the implemented topology is, in place of powering the capacitors directly through clocks, CMOS switch is used with clocks driving the gate terminals.
