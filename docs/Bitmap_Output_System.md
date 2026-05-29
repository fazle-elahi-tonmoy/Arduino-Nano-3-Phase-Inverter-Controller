# Bitmap Output System

## Introduction

One of the most important optimizations used in this project is the bitmap-based output system.

Most beginner Arduino projects use:

```cpp
digitalWrite(pin, HIGH);
digitalWrite(pin, LOW);
```

for output control.

While easy to understand, this method introduces significant software overhead and timing uncertainty.

For high-speed inverter applications, switching performance is critical.

This project therefore uses:

```cpp
PORTD = out;
```

to update all inverter outputs simultaneously.

---

# Why Not Use digitalWrite()?

The Arduino framework performs several operations whenever:

```cpp
digitalWrite()
```

is called.

Internally it must:

1. Identify the pin
2. Identify the corresponding port
3. Calculate the bit position
4. Modify the output register

This creates unnecessary overhead.

---

## Example

```cpp
digitalWrite(2, HIGH);
digitalWrite(3, LOW);
digitalWrite(4, HIGH);
digitalWrite(5, LOW);
digitalWrite(6, HIGH);
digitalWrite(7, LOW);
```

This requires six separate function calls.

Each call consumes processing time.

---

# Direct Port Manipulation

Instead of updating pins individually:

```cpp
PORTD = out;
```

updates all six inverter outputs simultaneously.

This provides:

* Faster switching
* Deterministic timing
* Reduced jitter
* Cleaner PWM generation

---

# AVR Port Structure

On the Arduino Nano:

```text
PORTD
```

controls:

```text
D0
D1
D2
D3
D4
D5
D6
D7
```

This project uses:

```text
D2
D3
D4
D5
D6
D7
```

for inverter control.

---

# Output Pin Mapping

| Pin | Function     |
| --- | ------------ |
| D2  | Phase A High |
| D3  | Phase A Low  |
| D4  | Phase B High |
| D5  | Phase B Low  |
| D6  | Phase C High |
| D7  | Phase C Low  |

---

# Configuring Output Pins

The firmware initializes:

```cpp
DDRD = B11111100;
```

Meaning:

```text
D2 → OUTPUT
D3 → OUTPUT
D4 → OUTPUT
D5 → OUTPUT
D6 → OUTPUT
D7 → OUTPUT
```

while:

```text
D0
D1
```

remain available for serial communication.

---

# The Output Byte

The inverter state is stored inside:

```cpp
byte out = 0;
```

Each bit represents one inverter output.

---

## Bit Layout

```text
Bit 7 → D7
Bit 6 → D6
Bit 5 → D5
Bit 4 → D4
Bit 3 → D3
Bit 2 → D2
Bit 1 → D1
Bit 0 → D0
```

Only bits 2–7 are used.

---

# Setting Individual Outputs

Example:

```cpp
out |= B00000100;
```

Result:

```text
D2 = HIGH
```

All other outputs remain unchanged.

---

Another example:

```cpp
out |= B00010000;
```

Result:

```text
D4 = HIGH
```

---

# Clearing Outputs

Example:

```cpp
out &= B11111011;
```

Result:

```text
D2 = LOW
```

---

Another example:

```cpp
out &= B11101111;
```

Result:

```text
D4 = LOW
```

---

# Building The Inverter State

The controller first calculates:

```text
Phase A State
Phase B State
Phase C State
```

based on SPWM comparisons.

The corresponding bits are then set or cleared.

Example:

```text
Phase A High = ON
Phase A Low  = OFF

Phase B High = OFF
Phase B Low  = ON

Phase C High = ON
Phase C Low  = OFF
```

Resulting byte:

```text
01010100
```

which is written directly to:

```cpp
PORTD
```

---

# Simultaneous Output Updates

One major advantage of this approach:

```cpp
PORTD = out;
```

updates all six outputs at exactly the same moment.

---

Using:

```cpp
digitalWrite()
```

would introduce timing differences between outputs.

Example:

```text
D2 updated
D3 updated
D4 updated
D5 updated
D6 updated
D7 updated
```

Each pin changes slightly later than the previous one.

For inverter applications this is undesirable.

---

# Deterministic Timing

The bitmap approach guarantees:

```text
All Outputs Updated Together
```

This improves:

* PWM accuracy
* Phase synchronization
* Waveform quality

---

# Performance Comparison

Approximate comparison:

| Method             | Relative Speed |
| ------------------ | -------------- |
| digitalWrite()     | Slow           |
| Direct Port Access | Very Fast      |

Typical improvement:

```text
20x to 50x Faster
```

depending on compiler optimization.

---

# Memory Efficiency

The entire inverter state is stored in:

```cpp
byte out;
```

requiring only:

```text
1 Byte
```

of memory.

This is extremely efficient for an ATmega328P.

---

# Why This Method Was Chosen

The controller performs:

```text
3 Sine Calculations
+
1 Triangle Calculation
+
6 PWM Comparisons
```

every control cycle.

Reducing output overhead was essential.

Using:

```cpp
PORTD = out;
```

allows more CPU time to be spent generating waveforms rather than toggling pins.

---

# Industrial Relevance

Direct register manipulation is commonly used in:

* Motor Drives
* Inverters
* Digital Power Supplies
* High-Speed Control Systems
* Industrial Automation Equipment

Understanding this technique is an important step beyond beginner-level Arduino programming.

---

# Educational Value

This section demonstrates:

* AVR Architecture
* Register-Level Programming
* Bit Manipulation
* Memory Optimization
* Real-Time Control Systems
* Embedded Performance Tuning

These techniques are widely used in professional embedded system development where timing and efficiency are critical.

---

# Further Study

Recommended topics:

* AVR Datasheet Study
* Bitwise Operations
* Register Programming
* Interrupt Optimization
* Direct Memory Access (DMA)
* Real-Time Embedded Systems
* High-Speed Digital Control
