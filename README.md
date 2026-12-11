# c-cpp-study

A personal lab for learning C and C++ by building small, useful engineering tools.

## Goal

I'm an electrical engineering student aiming for the automotive and aerospace industries. This repo is where I learn C and C++ through hands-on projects, so I can apply them to real engineering problems: circuits, sensor data, control systems, and communication protocols.

The first projects are calculators and similar tools. They are small enough to finish, they use real engineering formulas, and together they cover the basics of C: input and output, functions, types, loops, arrays, strings, structs, pointers, and bitwise operations.

## AI usage

The point of this repo is to learn C and C++ by writing the code myself, so AI is kept out of the code entirely.

- **Used for:** documentation only, such as READMEs, the roadmap, and project descriptions.
- **Not used for:** source code, tests, build scripts, debugging fixes, or code snippets. Everything under the project folders is written, compiled, and debugged by me.

If that ever changes, this section will be updated to say so.

## Conventions

- Every project solves a problem I could actually run into as an engineer.
- Each project has its own folder and its own README.
- Compile with warnings on (`-Wall -Wextra`) and fix all of them.
- Anything with math in it gets tested.
- Commit messages are in the past tense ("Added ...", "Fixed ...").
- Each project is developed on its own branch named `project/<project-name>` and merged into `main` when finished.

## Stage 1: Calculators and similar tools

Ordered roughly by difficulty.

| # | Project | What it is | What I practice |
|---|---------|------------|-----------------|
| 1 | [`01-basic-calculator`](01-basic-calculator) | A four-function command-line calculator with a few extras (remainder, power, square root). | Input/output, `switch`, loops, functions, error handling |
| 2 | [`02-ohms-law-calculator`](02-ohms-law-calculator) | Give it any two of voltage, current, resistance, and power and it solves for the other two. | Formulas in code, validation, `math.h`, unit prefixes |
| 3 | [`03-resistor-calculator`](03-resistor-calculator) | Voltage dividers, series and parallel combinations, and the nearest standard E24/E96 value. | Parsing values like `4k7`, arrays and tables, floating-point care |
| 4 | [`04-unit-converter`](04-unit-converter) | Converts engineering units such as length, speed, pressure, power, torque, and temperature. | Structs, lookup tables, argument parsing, table-driven design |
| 5 | [`05-number-base-converter`](05-number-base-converter) | Converts between binary, octal, decimal, and hex, and shows bitwise operations on fixed-width values. | Bitwise operators, `stdint.h`, two's complement, string parsing |
| 6 | [`06-expression-calculator`](06-expression-calculator) | Evaluates full expressions like `2*(3+4)-sqrt(16)` with correct precedence (stretch project). | Tokenizing, stacks, dynamic memory, parsing |

## Coming later

Planned, not started:
- **Stage 2, memory and data structures:** CSV sensor-log parser, ring buffer, dynamic array, linked list, hash map, command parser
- **Stage 3, numerical engineering:** matrix library, circuit and mechanical simulators, PID control simulation, filters and FFT
- **Stage 4, C++ proper:** classes and RAII, templates, unit-safe physical quantities, Kalman filter, unit tests
- **Stage 5, systems and protocols:** CAN frame decoder, binary protocol parser, telemetry simulator, multithreaded pipeline
- **Capstones:** flight dynamics simulator, vehicle simulator, signal analysis tool

## Repo layout

```
c-cpp-study/
├── README.md
├── .gitignore
├── 01-basic-calculator/
├── 02-ohms-law-calculator/
├── 03-resistor-calculator/
├── 04-unit-converter/
├── 05-number-base-converter/
└── 06-expression-calculator/
```

Each project follows the same internal structure: `include/`, `src/`, `tests/`, `docs/`, and a `Makefile` I write myself.

## Building

Each project has its own build instructions in its README. In general:

```
gcc -Wall -Wextra -std=c11 -o <name> <source files>
```
