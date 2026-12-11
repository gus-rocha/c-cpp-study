# 02 - Ohm's Law Calculator

A command-line tool that takes any two of voltage, current, resistance, and power, and solves for the other two.

## Why this project

Ohm's law and the power equations are the first formulas every electrical engineer uses. This project turns them into code, and it forces you to decide how a program should behave when the inputs don't make sense.

## Formulas

| Quantity | Symbol | Unit |
|----------|--------|------|
| Voltage | V | volts (V) |
| Current | I | amperes (A) |
| Resistance | R | ohms (Ω) |
| Power | P | watts (W) |

Relationships: `V = I·R`, `P = V·I`, `P = I²·R`, `P = V²/R`.

Given any two of the four, the other two can be found. There are six possible input pairs, and each needs its own formulas.

## Planned usage

The exact interface may change while I build it.

```
ohm --v 12 --r 330
ohm --i 20m --p 0.5
ohm --v 5 --i 100m
```

Values should accept prefixes: `m` (milli), `k` (kilo), `M` (mega), and `u` (micro).

## Edge cases to handle

- Fewer or more than two values given
- Zero or negative resistance
- Zero current or voltage where it leads to a division by zero
- The same quantity given twice
- Inputs that are physically valid but give unusually large or small results

## What I'm practicing

- Turning formulas into functions
- Validating input before computing
- `math.h` and floating-point behavior
- Parsing numbers with unit prefixes (a simple version, reused later in the resistor calculator)
- Writing tests with values worked out by hand

## Milestones

- [ ] Derive all six input-pair cases on paper
- [ ] One function per case, tested by hand
- [ ] Prefix parsing for input values
- [ ] Command-line argument handling and error messages
- [ ] Readable output formatting
- [ ] Tests for every pair and every edge case

## Project structure

```
02-ohms-law-calculator/
├── README.md        # this file
├── Makefile         # build rules (to be written)
├── include/         # public headers (.h)
├── src/             # implementation (.c), including main.c
├── tests/           # tests for the calculation functions
└── docs/            # notes, formulas, design decisions
```

Calculation logic lives in its own source files, separate from `main.c`, so it can be tested without going through the command line. Build output goes in `build/`, which git ignores.

## Building

Once the Makefile exists:

```
make
make test
make clean
```

Compiler flags: `-Wall -Wextra -std=c11`, with every warning fixed.

## Status

Not started.
