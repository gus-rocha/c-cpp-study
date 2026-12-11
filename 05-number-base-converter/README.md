# 05 - Number Base Converter

A command-line tool that converts between binary, octal, decimal, and hexadecimal, and shows what bitwise operations do on fixed-width values.

## Why this project

Registers, protocol fields, and CAN frames are all described in bits and hex. Being comfortable with bitwise operators is one of the most useful skills for embedded and automotive work, and this project builds it on the PC first.

## Planned features

| Feature | Notes |
|---------|-------|
| Base conversion | Binary, octal, decimal, and hex in both directions. |
| Fixed widths | 8, 16, and 32 bits, showing leading zeros. |
| Two's complement | Show the signed and unsigned reading of the same bits. |
| Bitwise operations | AND, OR, XOR, NOT, and shifts, with the bit patterns shown. |
| Bit manipulation | Set, clear, and toggle a given bit. |

## Planned usage

The exact interface may change while I build it.

```
base 255 --to bin
base 0xFF --to dec
base 0b1010 --width 8
bits 0xF0 and 0x3C
bits 0x01 shl 4
```

## Edge cases to handle

- Invalid digits for the chosen base (for example, `2` in binary)
- Values too large for the chosen width
- Negative numbers and two's complement display
- Shift amounts greater than or equal to the width
- Prefixes `0x`, `0b`, and `0` parsed correctly

## What I'm practicing

- Bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`)
- Fixed-width types from `stdint.h`
- Signed and unsigned behavior, and why shifting signed values is risky
- `strtol`-style parsing and checking for errors
- Printing values in different formats

## Milestones

- [ ] Parse numbers with `0x`, `0b`, and plain decimal
- [ ] Print a value in all four bases
- [ ] Fixed-width output with leading zeros
- [ ] Bitwise operations with visible bit patterns
- [ ] Set, clear, and toggle bit
- [ ] Two's complement display
- [ ] Tests for every operation at every width

## Project structure

```
05-number-base-converter/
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
