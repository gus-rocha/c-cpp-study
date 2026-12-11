# 01 - Basic Calculator

A command-line calculator written in C. It is the first project in the repo, so the goal is to get comfortable with the basics before the engineering formulas start.

## Why this project

Every program needs to read input, make a decision, compute something, and print a result. A calculator does all four in a very small space, and it makes you deal with bad input and division by zero from day one.

## Planned features

| Operation | Notes |
|-----------|-------|
| `+`, `-`, `*`, `/` | The four basic operations. |
| `%` | Remainder, for integers. |
| `^` | Power, using `math.h`. |
| `sqrt` | Square root, rejecting negative numbers. |

Two ways to use it:
- **One-shot:** pass the whole calculation as arguments and get one result.
- **Interactive:** a loop that keeps asking for calculations until you quit.

## Planned usage

The exact interface may change while I build it.

```
calc 12 + 3
calc 2 ^ 10
calc sqrt 144
calc            # starts interactive mode
```

## Edge cases to handle

- Division by zero and remainder by zero
- Invalid operators and non-numeric input
- Wrong number of arguments
- Overflow with very large numbers
- Negative numbers in `sqrt`

## What I'm practicing

- Reading input safely (and why `scanf` alone is not enough)
- `argc` and `argv`
- `switch` statements and loops
- Splitting code into functions, headers, and source files
- Returning error codes instead of printing from deep inside a function

## Milestones

- [ ] One function per operation, tested by hand
- [ ] Error handling for divide by zero and bad input
- [ ] One-shot mode with command-line arguments
- [ ] Interactive mode
- [ ] Tests for every operation and every edge case

## Project structure

```
01-basic-calculator/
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
