# SPWM Theory

## Introduction

Sinusoidal Pulse Width Modulation (SPWM) is one of the most widely used techniques for generating AC waveforms from a DC source.

Instead of directly generating a sinusoidal voltage, a high-frequency PWM waveform is produced whose average value follows a sinusoidal reference. After filtering, the resulting waveform closely resembles a pure sine wave.

SPWM is commonly used in:

* Variable Frequency Drives (VFD)
* Solar Inverters
* Uninterruptible Power Supplies (UPS)
* Motor Controllers
* Industrial Power Electronics

This project implements a software-based SPWM generator entirely on an Arduino Nano.

---

# Basic Principle

SPWM generation requires two waveforms:

1. Reference Sine Wave
2. Carrier Triangle Wave

The controller continuously compares these two signals.

```text
Reference Sine

        /\
       /  \
      /    \
-----/------\-----

Carrier Triangle

/\ /\ /\ /\ /\ /\ /\
\/ \/ \/ \/ \/ \/ \/
```

---

# Comparator Operation

At every instant:

```text
If Sine > Triangle
       Output HIGH

If Sine < Triangle
       Output LOW
```

This simple comparison creates a PWM signal whose duty cycle varies according to the sine wave amplitude.

---

# Resulting PWM

Near the sine peak:

```text
||||||||||||||||||
```

High duty cycle.

Near the sine zero crossing:

```text
||  ||  ||  ||
```

Low duty cycle.

The PWM waveform therefore contains information about the sinusoidal reference.

---

# Recovering the Sine Wave

When the PWM signal is passed through an LC filter:

```text
PWM
 ↓
LC Filter
 ↓
Sine Wave
```

High-frequency switching components are removed, leaving only the fundamental sinusoidal component.

---

# Why SPWM?

Compared with square-wave inverters:

| Feature       | Square Wave | SPWM      |
| ------------- | ----------- | --------- |
| Harmonics     | High        | Low       |
| Motor Noise   | High        | Low       |
| Efficiency    | Moderate    | High      |
| Power Quality | Poor        | Excellent |

---

# Three Phase SPWM

This project generates:

```text
Phase A = sin(ωt)

Phase B = sin(ωt + 120°)

Phase C = sin(ωt − 120°)
```

These three sinusoidal references are compared against the same carrier wave.

Result:

```text
Phase A PWM
Phase B PWM
Phase C PWM
```

which later drive a three-phase inverter bridge.

---

# Modulation Index

The modulation index determines output voltage.

Mathematically:

```text
M = Vreference / Vcarrier
```

Where:

* M = Modulation Index
* Vreference = Sine Amplitude
* Vcarrier = Triangle Amplitude

---

## Effects of Modulation Index

### M < 1

Linear region.

Produces clean SPWM.

### M = 1

Maximum sinusoidal output.

### M > 1

Overmodulation begins.

Waveform distortion increases.

---

# Frequency Relationship

This project uses:

```text
Fundamental Frequency = 50 Hz

Carrier Frequency = 1200 Hz
```

Frequency Ratio:

```text
1200 / 50 = 24
```

Meaning:

24 carrier cycles occur during one AC cycle.

---

# Harmonics

SPWM significantly reduces low-order harmonics.

Most harmonic energy shifts toward:

```text
Carrier Frequency
```

and its multiples.

These harmonics can easily be removed using an LC filter.

---

# Advantages of SPWM

## Better Waveform Quality

Produces a near-sinusoidal output.

---

## Lower Harmonics

Improves power quality.

---

## Reduced Motor Heating

Particularly important for induction motors.

---

## Improved Efficiency

Switching losses are manageable while maintaining excellent waveform quality.

---

## Industry Standard

SPWM remains one of the most common inverter control techniques used in industry.

---

# Implementation in This Project

Unlike many educational inverter projects, this controller:

* Does not use lookup tables
* Does not store waveform samples
* Generates sine references mathematically
* Generates carrier waveform mathematically
* Uses direct register manipulation for fast output updates

This provides excellent educational value while maintaining a compact codebase.

---

# Educational Value

Through this project, students can learn:

* Power Electronics
* AC Generation
* PWM Theory
* Three-Phase Systems
* Harmonic Reduction
* Embedded Control Systems
* Real-Time Signal Processing

---

# References

Suggested topics for further study:

* Space Vector PWM (SVPWM)
* Field Oriented Control (FOC)
* Harmonic Analysis
* Three-Phase Power Systems
* Inverter Design
* Motor Drives
