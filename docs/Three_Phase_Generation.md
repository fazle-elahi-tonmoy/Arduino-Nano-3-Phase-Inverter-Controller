# Three Phase Waveform Generation

## Introduction

The core purpose of this project is to generate three synchronized sinusoidal waveforms separated by 120° electrical phase difference.

These waveforms are later converted into SPWM signals which drive a three-phase inverter bridge.

Three-phase power systems are the backbone of modern industry and are widely used in:

* Industrial Motor Drives
* Variable Frequency Drives (VFD)
* Renewable Energy Systems
* Electric Vehicles
* Power Distribution Networks
* Automation Equipment

---

# What Is Three-Phase Power?

A three-phase system consists of three sinusoidal waveforms:

```text
Phase A
Phase B
Phase C
```

all having the same:

* Frequency
* Amplitude

but shifted by:

```text
120°
```

from one another.

---

# Mathematical Representation

The firmware generates:

```cpp
Phase_A = sin(ωt)

Phase_B = sin(ωt + 120°)

Phase_C = sin(ωt - 120°)
```

where:

```text
ω = Angular Frequency
t = Time
```

---

# Phase Relationship

The three generated waves appear as:

```text
Phase A

      /\          /\
     /  \        /  \
----/----\------/----\----

Phase B

  /\          /\
 /  \        /  \
/----\------/----\--------

Phase C

        /\          /\
       /  \        /  \
------/----\------/----\--
```

Each phase remains separated by:

```text
120°
```

throughout operation.

---

# Implementation in Firmware

The code calculates:

```cpp
sine1 = sin(omega_sin * time);

sine2 = sin(
(omega_sin * time) + theta_sin
);

sine3 = sin(
(omega_sin * time) - theta_sin
);
```

where:

```cpp
theta_sin = 2.0944
```

which equals:

```text
120°
```

in radians.

---

# Why 120 Degrees?

Three-phase systems require equal spacing.

A complete cycle contains:

```text
360°
```

Dividing equally among three phases:

```text
360° / 3

= 120°
```

This ensures balanced operation.

---

# Balanced Three Phase System

At any moment:

```text
Phase A
+
Phase B
+
Phase C

= 0
```

This balance is one of the main reasons three-phase systems are highly efficient.

---

# Rotating Magnetic Field

One of the most important advantages of three-phase systems is the creation of a rotating magnetic field.

When the three phases energize a motor:

```text
Phase A
   ↓
Phase B
   ↓
Phase C
```

the magnetic field appears to rotate continuously.

---

## Visualization

```text
Time 1

A = Maximum
B = Negative
C = Negative

Time 2

B = Maximum
A = Negative
C = Negative

Time 3

C = Maximum
A = Negative
B = Negative
```

This sequence creates rotational motion without mechanical commutation.

---

# Why Not Single Phase?

Single-phase systems create a pulsating magnetic field.

Example:

```text
Forward
Backward
Forward
Backward
```

This results in:

* Lower starting torque
* More vibration
* Reduced efficiency

---

Three-phase systems produce:

```text
Continuous Rotation
```

which provides:

* Smooth operation
* High efficiency
* Better torque characteristics

---

# Output Frequency

The firmware defines:

```cpp
#define sin_freq 50
```

which generates:

```text
50 Hz
```

three-phase output.

---

# Angular Frequency

Angular frequency is calculated using:

```text
ω = 2πf
```

For:

```text
f = 50 Hz
```

we obtain:

```text
ω ≈ 314.16 rad/s
```

This value is used to calculate all three phase references.

---

# Importance in Inverter Design

The generated sine waves are not directly connected to the output.

Instead:

```text
Three Phase References
          ↓
SPWM Generator
          ↓
Gate Signals
          ↓
MOSFET Bridge
          ↓
Three Phase AC Output
```

The quality of the generated references directly affects:

* Motor performance
* Harmonic distortion
* Output voltage quality

---

# Three Phase SPWM Process

For each phase:

```text
Phase A Sine
      ↓
Compare with Triangle
      ↓
PWM_A

Phase B Sine
      ↓
Compare with Triangle
      ↓
PWM_B

Phase C Sine
      ↓
Compare with Triangle
      ↓
PWM_C
```

This creates three synchronized SPWM waveforms.

---

# Benefits of Three Phase Systems

## Constant Power Transfer

Unlike single-phase systems, power delivery remains nearly constant.

---

## Higher Efficiency

Less conductor material is required for the same power level.

---

## Better Motor Performance

Provides:

* Smooth torque
* Lower vibration
* Higher efficiency

---

## Industrial Standard

Most industrial equipment operates using:

```text
3-Phase AC
```

making three-phase inverter control an essential engineering skill.

---

# Why This Algorithm Was Chosen

The project generates all three phases mathematically instead of using lookup tables.

Advantages:

* Minimal memory usage
* Continuous waveform resolution
* Easy frequency modification
* Cleaner implementation
* Better educational value

By changing:

```cpp
sin_freq
```

the entire inverter frequency can be modified instantly without rebuilding waveform tables.

---

# Educational Value

This section demonstrates:

* Three Phase Power Systems
* AC Generation
* Phase Relationships
* Rotating Magnetic Fields
* Mathematical Signal Generation
* Industrial Motor Drive Fundamentals
* Embedded Control Systems

These concepts form the foundation of modern inverter and motor control technologies.

---

# Further Study

Recommended topics:

* Star and Delta Connections
* Induction Motors
* Synchronous Motors
* Space Vector PWM
* Field Oriented Control (FOC)
* Variable Frequency Drives
* Industrial Power Systems
