# Power Stage Integration

## Introduction

The Arduino Nano in this project only generates the control signals required for inverter operation.

The actual power conversion is performed by an external power stage consisting of:

* Gate Drivers
* MOSFETs or IGBTs
* DC Power Source
* Output Filter
* Load

Understanding how the generated SPWM signals interact with the power stage is essential for building a complete inverter system.

---

# System Overview

The complete inverter architecture is:

```text
Arduino Nano
      │
      ▼
SPWM Generator
      │
      ▼
Gate Driver Stage
      │
      ▼
3-Phase Bridge
      │
      ▼
LC Filter
      │
      ▼
3-Phase AC Output
```

The Arduino is responsible only for waveform generation.

The power stage handles energy conversion.

---

# Six Output Signals

The firmware generates six outputs:

| Signal       | Function     |
| ------------ | ------------ |
| Phase A High | Upper MOSFET |
| Phase A Low  | Lower MOSFET |
| Phase B High | Upper MOSFET |
| Phase B Low  | Lower MOSFET |
| Phase C High | Upper MOSFET |
| Phase C Low  | Lower MOSFET |

Together these signals control a full three-phase bridge.

---

# Three-Phase Bridge Topology

The inverter bridge consists of six switching devices.

```text
        DC+

         │
   ┌─────┼─────┐
   │     │     │

  AH    BH    CH

   │     │     │

   A     B     C

   │     │     │

  AL    BL    CL

   │     │     │

   └─────┼─────┘
         │

        DC-
```

Where:

```text
AH = Phase A High
AL = Phase A Low

BH = Phase B High
BL = Phase B Low

CH = Phase C High
CL = Phase C Low
```

---

# Why Gate Drivers Are Required

The Arduino outputs:

```text
5V Logic Signals
```

These are insufficient for directly driving power MOSFETs or IGBTs.

A dedicated gate driver is required.

---

# Recommended Gate Drivers

## IR2110

Popular high-side and low-side driver.

Advantages:

* Bootstrap support
* High voltage operation
* Widely available

---

## IR2101

Simplified half-bridge driver.

Useful for compact designs.

---

## TLP250

Optically isolated gate driver.

Provides:

* Electrical isolation
* Noise immunity

---

## HCPL3120

Industrial-grade isolated gate driver.

Suitable for:

* High-power systems
* IGBT applications

---

# Typical Connection

```text
Arduino Output
       │
       ▼
 Gate Driver
       │
       ▼
 MOSFET Gate
```

The driver amplifies the control signal and provides the required gate charge current.

---

# MOSFET Selection

Common low-voltage options:

| Device  | Application            |
| ------- | ---------------------- |
| IRF3205 | 12V Systems            |
| IRLZ44N | Logic Level Systems    |
| IRFP260 | Medium Power Inverters |

---

# IGBT Selection

For higher voltages:

| Device    | Application          |
| --------- | -------------------- |
| FGA25N120 | Industrial Inverters |
| HGTG30N60 | Motor Drives         |
| IKW40N120 | High Power Systems   |

---

# DC Bus Voltage

Possible operating voltages:

```text
12V
24V
48V
96V
310V
```

depending on:

* MOSFET Rating
* Driver Rating
* Application Requirements

---

# Dead-Time Considerations

## What Is Shoot-Through?

Consider one inverter leg:

```text
AH
 │
 A
 │
AL
```

If:

```text
AH = ON
AL = ON
```

simultaneously:

```text
DC+
 │
MOSFET
 │
MOSFET
 │
DC-
```

creates a direct short circuit.

This condition is known as:

```text
Shoot-Through
```

and can destroy power devices instantly.

---

# Dead-Time

To prevent shoot-through:

```text
AH OFF
   ↓
Delay
   ↓
AL ON
```

A small delay is inserted between switching events.

Typical values:

```text
500 ns
to
5 µs
```

depending on hardware.

---

# Important Note

The current firmware does not implement dedicated dead-time insertion.

When connecting to real hardware:

```text
External Gate Driver
or
Hardware Dead-Time Logic
```

should be used.

---

# Output Filtering

The generated SPWM signal contains:

```text
50 Hz Fundamental
+
1200 Hz Carrier
```

To recover the sinusoidal output:

```text
SPWM
  │
  ▼
LC Filter
  │
  ▼
Sine Wave
```

is used.

---

# LC Filter Components

## Inductor

Blocks high-frequency switching components.

---

## Capacitor

Smooths output voltage.

---

# Filter Example

For low-power demonstration systems:

```text
L = 1mH
C = 10µF
```

may be sufficient.

Actual values depend on:

* Switching Frequency
* Load
* Power Rating

---

# Output Waveform

Before filtering:

```text
|||| |||||| |||||||| ||||
```

After filtering:

```text
      /\
     /  \
    /    \
---/------\---
```

A near-sinusoidal waveform is obtained.

---

# Load Types

The inverter can drive:

## Resistive Loads

Examples:

* Lamps
* Heaters

---

## Inductive Loads

Examples:

* Motors
* Transformers
* Solenoids

---

## Mixed Loads

Examples:

* Industrial Equipment
* Pumps
* Compressors

---

# Safety Considerations

Working with inverter hardware can be dangerous.

Always include:

* Fuse Protection
* Overcurrent Protection
* Thermal Protection
* Proper Isolation
* Emergency Shutdown

---

# Recommended Protection Features

## Overcurrent Protection

Protects MOSFETs from excessive load current.

---

## Undervoltage Lockout

Prevents unstable gate drive operation.

---

## Thermal Shutdown

Protects power devices from overheating.

---

## Short Circuit Protection

Improves reliability.

---

# Scaling The Design

The same control algorithm can be used for:

### Low Voltage Systems

```text
12V
24V
48V
```

Suitable for educational projects.

---

### Medium Voltage Systems

```text
96V
120V
```

Suitable for motor control experiments.

---

### High Voltage Systems

```text
310V DC Bus
```

Used in grid-level inverter research.

Additional safety precautions are mandatory.

---

# Why This Architecture Was Chosen

Separating:

```text
Control Logic
```

from

```text
Power Electronics
```

provides several advantages:

* Easier debugging
* Safer development
* Hardware flexibility
* Better scalability

The same firmware can be reused with different power stages.

---

# Educational Value

This section demonstrates:

* Three-Phase Bridge Operation
* MOSFET Gate Driving
* IGBT Control
* Inverter Hardware Design
* Power Electronics Fundamentals
* Dead-Time Concepts
* Output Filtering
* Industrial Motor Drive Architecture

Understanding these concepts is essential for anyone interested in inverter design, motor drives, renewable energy systems, or industrial automation.

---

# Further Study

Recommended topics:

* Half-Bridge Drivers
* Full-Bridge Inverters
* Bootstrap Circuits
* Dead-Time Insertion
* LC Filter Design
* Harmonic Analysis
* Motor Drive Electronics
* Industrial Power Converters
