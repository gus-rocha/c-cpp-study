# 04 - Unit Converter

A command-line converter for engineering units, driven by a lookup table.

## Why this project

Engineering mixes units constantly: mm and inches, km/h and m/s, psi and bar, hp and kW, N·m and lb·ft. A converter is a good first use of structs and tables, and it shows why data-driven code is better than a long `if` chain.

## Planned unit categories

| Category | Examples |
|----------|----------|
| Length | mm, cm, m, km, in, ft, mi |
| Speed | m/s, km/h, mph, knots |
| Pressure | Pa, kPa, bar, psi |
| Power | W, kW, hp |
| Torque | N·m, lb·ft |
| Mass | g, kg, lb |
| Temperature | °C, °F, K |

## How it works

Every unit stores a factor to a base unit of its category. Converting means going from the source unit to the base unit and then from the base unit to the target. This means adding a unit is one new table entry, not a new set of functions.

Temperature needs an offset as well as a factor, so the table has to handle that case.

## Planned usage

The exact interface may change while I build it.

```
convert 100 km/h mph
convert 32 degF degC
convert 14.7 psi bar
convert --list length
```

## Edge cases to handle

- Unknown units and units from different categories (for example, `kg` to `km`)
- Negative values where they make no physical sense, and where they do (temperature)
- Absolute zero as the lower limit for temperature
- Case sensitivity in unit names
- Very large and very small values

## What I'm practicing

- Structs and arrays of structs
- Table-driven design
- Searching a table and handling "not found"
- String comparison and argument parsing
- Reusing the value and prefix parsing from earlier projects

## Milestones

- [ ] Table design for one category (length), tested by hand
- [ ] Generic conversion function using the base unit
- [ ] More categories added to the table
- [ ] Temperature with offsets
- [ ] Command-line interface, `--list`, and error messages
- [ ] Tests for round trips (convert there and back, get the same value)

## Project structure

```
04-unit-converter/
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
