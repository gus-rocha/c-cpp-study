# 03 - Resistor Calculator

A command-line tool for everyday resistor calculations, written in C.

## Why this project

Resistor math comes up constantly in electronics: setting a voltage with a divider, combining resistors, or finding a real part for a value the formulas give you. This project also builds the value parser (`4k7`, `2.2M`) that later projects reuse.

## Planned features

| Command | What it does |
|---------|--------------|
| `divider` | Computes the output voltage of a divider from Vin, R1, and R2. Can also solve for the missing resistor given a target Vout. |
| `series` | Total resistance of resistors in series. |
| `parallel` | Total resistance of resistors in parallel. |
| `nearest` | Finds the nearest standard value in the E24 or E96 series for a target resistance. |

Resistor values accept engineering suffixes (`4k7`, `10k`, `2.2M`).

## Formulas

- Series: `R = R1 + R2 + ... + Rn`
- Parallel: `1/R = 1/R1 + 1/R2 + ... + 1/Rn`
- Divider: `Vout = Vin · R2 / (R1 + R2)`
- Solving for R2 given a target Vout: `R2 = R1 · Vout / (Vin - Vout)`

## Nearest standard value

The E24 and E96 series repeat every decade, so only one decade of values is stored. For a target value:
1. Scale it down to between 1 and 10 and remember the power of ten.
2. Find the closest entry in the table.
3. Scale back up.

"Closest" should be measured by ratio, not by absolute difference, because resistor tolerances are percentages.

## Planned usage

The exact interface may change while I build it.

```
resistor-calc divider --vin 5 --r1 10k --r2 4k7
resistor-calc series 1k 2k2 470
resistor-calc parallel 10k 10k
resistor-calc nearest 3.3k --series E24
```

## Edge cases to handle

- Parallel combination with a 0 Ω resistor
- Negative or zero resistances
- Empty input list
- Vout greater than or equal to Vin when solving for a resistor
- Malformed values such as `abc` or `4kk7`
- Targets that fall between two decades

## What I'm practicing

- Parsing input and validating it
- Arrays and constant tables (the E-series)
- Splitting code into headers and source files
- Pointers and error codes for functions that can fail
- Floating-point pitfalls: compare with a tolerance, never `==`

## Milestones

- [ ] `series`, `parallel`, and `divider` functions, tested by hand
- [ ] Value parser (`4k7`, `10k`, `2.2M`) with its own tests
- [ ] `nearest` with the E24 table, then E96
- [ ] `divider` solving for a missing resistor
- [ ] Command-line interface and usage message
- [ ] Readable output formatting (showing `4700` as `4.7k`)

## Project structure

```
03-resistor-calculator/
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
