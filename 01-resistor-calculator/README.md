# 01 - Resistor Calculator

A command-line tool for everyday resistor calculations, written in C.

## Why this project

Resistor math comes up constantly in electronics: setting a voltage with a divider, combining resistors, or finding a real part for a value the formulas give you. This tool does those calculations from the terminal, and it is the first project in the repo for learning C basics: input/output, functions, basic types, loops, and `math.h`.

## Planned features

| Command | What it does |
|---------|--------------|
| `divider` | Computes the output voltage of a divider from Vin, R1, and R2. Can also solve for the missing resistor given a target Vout. |
| `series` | Total resistance of resistors in series. |
| `parallel` | Total resistance of resistors in parallel. |
| `nearest` | Finds the nearest standard value in the E24 or E96 series for a target resistance. |

Resistor values should accept engineering suffixes (`4k7`, `10k`, `2.2M`).

## Planned usage

The exact interface may change while I build it.

```
resistor-calc divider --vin 5 --r1 10k --r2 4k7
resistor-calc series 1k 2k2 470
resistor-calc parallel 10k 10k
resistor-calc nearest 3.3k --series E24
```

## Project structure

```
01-resistor-calculator/
├── README.md        # this file
├── Makefile         # build rules (to be written)
├── .gitignore       # keeps build output out of git
├── include/         # public headers (.h)
├── src/             # implementation (.c), including main.c
├── tests/           # unit tests for the calculation functions
├── docs/            # notes, formulas, design decisions
└── build/           # compiled output, generated and ignored by git
```

The calculation logic lives in its own source files, separate from `main.c`. That keeps the math testable without going through the command line.

## Building

Once the Makefile exists:

```
make
make test
make clean
```

Compiler flags: `-Wall -Wextra -std=c11`, with all warnings fixed.

## What I'm practicing

- Reading and validating user input
- Splitting code into functions, headers, and source files
- Basic types and unit-aware parsing (`4k7` style values)
- Loops and arrays (E-series tables)
- `math.h` and floating-point pitfalls
- Writing tests for numerical code

## Status

Not started.
