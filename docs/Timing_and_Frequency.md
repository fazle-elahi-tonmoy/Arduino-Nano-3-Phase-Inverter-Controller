# Timing and Frequency Analysis

## Introduction

The quality of any inverter depends heavily on the relationship between:

* Fundamental Frequency
* Carrier Frequency
* Modulation Ratio
* Switching Timing

This project was designed to generate a standard industrial three-phase output while remaining computationally efficient enough to run on an Arduino Nano.

The chosen frequencies provide a good balance between:

* Waveform quality
* Computational complexity
* Switching losses
* Hardware limitations

---

# Fundamental Frequency

The inverter output frequency is defined as:

```cpp
#define sin_freq 50
```

Resulting in:

```text
50 Hz
```

This is the standard power frequency used in:

* Bangladesh
* Europe
* Asia
* Most industrial systems

---

# Why 50 Hz?

Most industrial equipment is designed around:

```text
50 Hz AC
```

Including:

* Induction Motors
* Transformers
* Pumps
* Fans
* Industrial Machines

Using a 50 Hz reference allows the inverter to generate a familiar utility-grade waveform.

---

# Angular Frequency

The sine generator uses:

```text
ω = 2πf
```

Where:

```text
f = 50 Hz
```

Therefore:

```text
ω = 2 × π × 50

ω ≈ 314.16 rad/s
```

This value is used to generate all three phase references.

---

# Carrier Frequency

The PWM carrier frequency is defined as:

```cpp
#define tri_freq 1200
```

Resulting in:

```text
1200 Hz
```

triangle wave generation.

---

# Why 1200 Hz?

The carrier frequency determines:

* PWM resolution
* Harmonic distribution
* Switching losses

Choosing a higher carrier frequency:

```text
Improves waveform quality
```

but also increases:

```text
Switching Losses
```

and CPU workload.

---

# Frequency Ratio

One of the most important SPWM parameters is:

```text
Carrier Frequency
-----------------
Fundamental Frequency
```

For this project:

```text
1200
----
 50
```

Result:

```text
24
```

---

# What Does This Mean?

For every:

```text
1 AC Cycle
```

there are:

```text
24 Carrier Cycles
```

generated.

Visualization:

```text
Sine Wave

      /\
     /  \
    /    \
---/------\---

Carrier

/\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\ /\
```

Multiple PWM pulses are created within every sine cycle.

---

# PWM Resolution

Higher carrier frequencies generate:

```text
More PWM Pulses
```

per sine cycle.

This improves:

* Output smoothness
* Harmonic performance
* Motor operation

---

# Timing Relationships

One complete AC cycle:

```text
1 / 50

= 20 ms
```

---

One carrier cycle:

```text
1 / 1200

= 0.833 ms
```

---

Therefore:

```text
20 ms
-----
0.833 ms

≈ 24
```

carrier periods fit inside one AC cycle.

---

# Impact On Harmonics

SPWM works by moving harmonic energy away from:

```text
50 Hz
```

and toward:

```text
1200 Hz
```

and its multiples.

This makes filtering easier.

---

# Harmonic Distribution

Without PWM:

```text
Square Wave
```

contains strong:

* 3rd Harmonic
* 5th Harmonic
* 7th Harmonic

and many others.

---

With SPWM:

Most unwanted energy shifts toward:

```text
1200 Hz
2400 Hz
3600 Hz
```

which can be removed using simple filters.

---

# Output Filter Considerations

A typical inverter output uses:

```text
LC Filter
```

to recover the sinusoidal waveform.

```text
PWM
 ↓
LC Filter
 ↓
Sine Wave
```

The higher the carrier frequency:

```text
Easier Filtering
```

becomes.

---

# Trade-Off Analysis

## Low Carrier Frequency

Advantages:

* Lower switching losses
* Less CPU usage

Disadvantages:

* Poor waveform quality
* More harmonic distortion

---

## High Carrier Frequency

Advantages:

* Cleaner output
* Better motor performance

Disadvantages:

* Higher switching losses
* Increased processor workload

---

# Why 1200 Hz Was Chosen

For an Arduino Nano:

```text
1200 Hz
```

provides:

* Good waveform quality
* Reliable execution
* Stable operation
* Reasonable computational load

without requiring:

* Hardware timers
* Interrupt scheduling
* Dedicated DSP hardware

---

# Real-Time Processing Requirements

Every control cycle performs:

```text
Generate Triangle
       +
Generate Phase A
       +
Generate Phase B
       +
Generate Phase C
       +
Perform Comparisons
       +
Update Outputs
```

The selected frequencies ensure all calculations can be completed comfortably within available CPU time.

---

# Synchronization

The sine and carrier generators are both derived from:

```text
System Time
```

which ensures:

* Stable frequency
* Consistent phase relationship
* Predictable PWM generation

---

# Effect On Motor Control

When connected to a three-phase motor:

Higher carrier frequencies generally provide:

* Smoother torque
* Reduced vibration
* Lower audible noise

while maintaining accurate frequency control.

---

# Frequency Scalability

One advantage of this implementation is that changing the output frequency is extremely simple.

Example:

```cpp
#define sin_freq 60
```

immediately produces:

```text
60 Hz Output
```

without:

* Regenerating lookup tables
* Recalculating waveform samples
* Modifying memory structures

---

# Educational Value

This section demonstrates:

* Frequency Analysis
* PWM Timing
* Harmonic Distribution
* Carrier Selection
* Inverter Design Trade-Offs
* Real-Time Embedded Processing

Understanding these relationships is essential when designing motor drives, solar inverters, UPS systems, and industrial power converters.

---

# Further Study

Recommended topics:

* Switching Loss Analysis
* Harmonic Spectra
* Fourier Analysis
* PWM Resolution
* Variable Frequency Drives
* Space Vector PWM
* Digital Signal Processing
* Motor Drive Design
