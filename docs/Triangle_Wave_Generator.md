# Triangle Wave Generator

## Introduction

One of the most interesting aspects of this project is the generation of the carrier waveform.

Most inverter implementations use:

* Lookup Tables
* Pre-calculated Arrays
* Timer-Based Sampling

to generate a triangular carrier.

This project takes a different approach.

Instead of storing samples in memory, the triangular waveform is generated mathematically in real-time.

This reduces memory usage while maintaining excellent waveform accuracy.

---

# Why a Triangle Wave?

In SPWM systems, a triangular carrier is compared against sinusoidal reference waves.

```text
Reference Sine
       /\
      /  \
     /    \
----/------\----

Triangle Carrier
 /\  /\  /\  /\
/  \/  \/  \/  \
```

The comparison between these two signals generates the PWM pattern.

---

# Mathematical Generation

The carrier wave is generated using:

```cpp
tri = 4 * abs(x - floor(x + 0.5)) - 1;
```

This expression creates a perfectly symmetrical triangle wave ranging from:

```text
-1
to
+1
```

without storing any waveform samples.

---

# Breaking Down The Equation

## Step 1 – Fractional Position

The variable:

```text
x
```

represents the current position within the waveform cycle.

Example:

```text
0.0
0.1
0.2
...
0.9
1.0
```

---

## Step 2 – Wave Reflection

The expression:

```cpp
abs(x - floor(x + 0.5))
```

creates a repeating mirrored ramp.

Example:

```text
0
0.1
0.2
0.3
0.4
0.5
0.4
0.3
0.2
0.1
0
```

This forms the foundation of the triangle wave.

---

## Step 3 – Scaling

The multiplier:

```cpp
4 *
```

expands the waveform amplitude.

---

## Step 4 – Centering

The subtraction:

```cpp
-1
```

shifts the waveform so that it oscillates between:

```text
-1 and +1
```

---

# Resulting Waveform

```text
      /\
     /  \
    /    \
   /      \
  /        \
 /          \
/            \
\            /
 \          /
  \        /
   \      /
    \    /
     \  /
      \/
```

This is the carrier waveform used by the SPWM generator.

---

# Advantages Over Lookup Tables

## No Memory Consumption

Traditional methods:

```cpp
float triangle[256];
```

consume RAM or Flash memory.

This project uses:

```text
0 bytes
```

for waveform storage.

---

## Infinite Resolution

Lookup tables are limited by:

```text
Number of Samples
```

Example:

```text
64 Samples
128 Samples
256 Samples
```

This mathematical approach generates values continuously.

Resolution is limited only by floating-point precision.

---

## Easy Frequency Modification

Changing:

```cpp
tri_freq
```

immediately changes carrier frequency.

No need to regenerate tables.

---

## Perfect Symmetry

The waveform remains:

```text
Symmetrical
Balanced
Periodic
```

regardless of frequency.

---

# Comparison With Lookup Tables

| Feature          | Lookup Table | Mathematical Generation |
| ---------------- | ------------ | ----------------------- |
| Memory Usage     | High         | Very Low                |
| Resolution       | Fixed        | Continuous              |
| Frequency Change | Difficult    | Easy                    |
| Code Complexity  | Moderate     | Low                     |
| Scalability      | Limited      | Excellent               |

---

# Why This Method Was Chosen

The project targets:

```text
Arduino Nano
```

which has only:

```text
2 KB SRAM
```

Using lookup tables would unnecessarily consume memory.

By generating the waveform mathematically:

* RAM usage remains low
* Flash usage is reduced
* Waveform quality remains high
* Frequency changes become trivial

This makes the design ideal for educational experimentation and low-cost inverter development.

---

# Carrier Frequency

The firmware defines:

```cpp
#define tri_freq 1200
```

Resulting in:

```text
1200 Hz Carrier
```

---

# Relationship To SPWM

The generated carrier is continuously compared with:

```text
Phase A Sine
Phase B Sine
Phase C Sine
```

Whenever:

```text
Sine > Triangle
```

Output becomes HIGH.

Otherwise:

```text
Output becomes LOW.
```

This process generates the final SPWM gate signals.

---

# Educational Value

This section demonstrates:

* Mathematical Waveform Synthesis
* Signal Processing
* SPWM Fundamentals
* Memory Optimization
* Embedded System Design

It also shows how complex waveforms can be generated without storing large arrays, an important technique in resource-constrained embedded systems.

---

# Further Study

Suggested topics:

* Sawtooth Wave Generation
* DDS (Direct Digital Synthesis)
* Lookup Table Optimization
* SPWM Carrier Design
* Space Vector PWM
* Real-Time Signal Processing
