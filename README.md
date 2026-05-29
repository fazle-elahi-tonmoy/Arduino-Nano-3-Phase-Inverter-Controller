# Arduino Nano 3-Phase Inverter Controller

A high-speed 3-phase SPWM inverter controller implemented on an Arduino Nano using direct port manipulation and mathematical waveform generation.

Unlike traditional lookup-table approaches, this project generates both sinusoidal reference waves and the triangular carrier wave mathematically in real-time, resulting in excellent waveform accuracy while minimizing memory usage.

The controller produces six complementary gate signals suitable for driving a 3-phase MOSFET or IGBT inverter bridge.

---

# Project Overview

This project was developed as an experiment in efficient 3-phase inverter generation on low-cost microcontrollers.

The system generates:

* Three 50 Hz sinusoidal reference waves
* 120° phase displacement
* 1200 Hz triangular carrier wave
* Sinusoidal PWM (SPWM)
* Six gate-drive outputs

The generated outputs can be connected to:

* MOSFET Gate Drivers
* IGBT Drivers
* Half-Bridge Drivers
* Full 3-Phase Inverter Stages

---

# Features

## Real-Time SPWM Generation

The controller generates PWM directly from mathematical equations.

No lookup tables are required.

---

## Three Phase Output

Three sinusoidal references are generated:

```text
Phase A = sin(ωt)

Phase B = sin(ωt + 120°)

Phase C = sin(ωt − 120°)
```

---

## Bitmapped Output Switching

Instead of:

```cpp
digitalWrite()
```

the controller uses:

```cpp
PORTD = out;
```

which provides significantly faster switching performance.

---

## Direct Register Manipulation

```cpp
DDRD = B11111100;
```

Configures D2–D7 as inverter outputs.

---

## Low Memory Usage

* No sine lookup tables
* No waveform buffers
* No large arrays

Everything is calculated mathematically.

---

# Hardware Used

| Component            | Purpose               |
| -------------------- | --------------------- |
| Arduino Nano         | Main Controller       |
| MOSFET Driver        | Gate Drive Stage      |
| MOSFET / IGBT Bridge | Power Stage           |
| DC Source            | Input Power           |
| LC Filter            | Output Smoothing      |
| Oscilloscope         | Waveform Verification |

---

# Documentation

Detailed explanations are available inside the `docs` folder.

* [SPWM Theory](docs/SPWM_Theory.md)
* [Triangle Wave Generator](docs/Triangle_Wave_Generator.md)
* [Three Phase Generation](docs/Three_Phase_Generation.md)
* [Bitmap Output System](docs/Bitmap_Output_System.md)
* [Timing and Frequency](docs/Timing_and_Frequency.md)
* [Performance Optimization](docs/Performance_Optimization.md)
* [Power Stage Integration](docs/Power_Stage_Integration.md)

---

# Why This Project Is Different

Most Arduino inverter projects use lookup tables and timer interrupts.

This project intentionally avoids both.

Advantages:

* Lower memory usage
* Higher waveform resolution
* Easier frequency modification
* Simpler codebase
* Faster output updates

---

# Applications

* Solar Inverters
* VFD Research
* Three Phase Motor Control
* Educational Demonstration
* SPWM Research
* Power Electronics Training

---

# Repository Structure

```text
3_Phase_Inverter_Controller/

├── Inverter_Controller_3_Phase.ino
│
├── docs/
│   ├── SPWM_Theory.md
│   ├── Triangle_Wave_Generator.md
│   ├── Three_Phase_Generation.md
│   ├── Bitmap_Output_System.md
│   ├── Timing_and_Frequency.md
│   ├── Performance_Optimization.md
│   ├── Power_Stage_Integration.md
│   └── Future_Improvements.md
│
└── README.md
```

---

# Future Improvements

* Dead-Time Generator
* Hardware Timer Control
* Space Vector PWM (SVPWM)
* Closed Loop Feedback
* LCD Monitoring
* Overcurrent Protection
* Thermal Protection

---

# Author

**Fazle Elahi Tonmoy**

Areas of Interest:

* Robotics
* Embedded Systems
* Power Electronics
* Industrial Automation

---
