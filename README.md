# Inverter Layout

A CMOS inverter VLSI layout project designed and simulated in **Microwind** (v3.1). The repository contains two alternative mask-level layouts of a standard CMOS inverter, each with its layout view and transient simulation results.

## Overview

- **Tool:** Microwind 3.1, CMOS 0.25 µm process, 6 metal layers, 2.5 V supply.
- **Design:** Standard CMOS inverter (one PMOS pull-up, one NMOS pull-down) built at the mask/layout level using rectangle geometry across N-Well (NW), P+/N+ diffusion (DP/DN), polysilicon (PO), contact (CO), and metal (ME) layers.
- **Layouts:** Two versions of the same inverter (`Part 1` and `Part 2`) with different transistor placement/routing, each saved as a Microwind `.MSK` mask file.
- **Simulation:** Each layout includes a transient (voltage vs. time) simulation showing the `IN`/`OUT` waveforms, propagation delays, and estimated power consumption, as reported by Microwind's analog simulator.

## Repository Structure

```
Inverter-Layout--main/
├── Part 1/
│   ├── Inverter1.MSK           # Microwind mask/layout file
│   ├── Inverter1.png           # Layout view (Vdd, Vss, IN, OUT)
│   └── Inverter1-Output.png    # Transient simulation waveform
├── Part 2/
│   ├── Inverter2.MSK           # Microwind mask/layout file
│   ├── Inverter2.png           # Layout view (Vdd, Vss, IN, OUT)
│   └── Inverter2-Output.png    # Transient simulation waveform
├── LICENSE                     # MIT License
└── README.md
```

## Layouts and Simulation Results

### Part 1

| Layout | Simulation |
|---|---|
| ![Inverter 1 Layout](Part%201/Inverter1.png) | ![Inverter 1 Simulation](Part%201/Inverter1-Output.png) |

Propagation delays of roughly 30/18 ps and 42/18 ps, with simulated power consumption of ~26.3 µW.

### Part 2

| Layout | Simulation |
|---|---|
| ![Inverter 2 Layout](Part%202/Inverter2.png) | ![Inverter 2 Simulation](Part%202/Inverter2-Output.png) |

Propagation delays of roughly 34/22 ps and 51/22 ps, with simulated power consumption of ~38.4 µW.

## How to Open

The `.MSK` files can be opened directly in [Microwind](https://www.microwind.org/) (the layout editor used to create them). Once loaded, the built-in analog/transient simulator can be run to reproduce the `IN`/`OUT` voltage waveforms and delay/power measurements shown in the output screenshots.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

## Author

Qusai AlHaj Hasan — [GitHub](https://github.com/QusaiAlHajHasan-IoT)
