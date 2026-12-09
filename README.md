# c-cpp-study

A personal lab for learning C and C++ by building small, useful engineering tools.

## Goal

I'm an electrical engineering student aiming for the automotive and aerospace industries. This repo is where I learn C and C++ through hands-on projects, so I can apply them to real engineering problems: circuits, sensor data, control systems, and communication protocols.

Rules I follow:
- Every project solves a problem I could actually run into as an engineer.
- Compile with warnings on (`-Wall -Wextra`) and fix them.
- Each project lives in its own folder with its own README.
- Anything with math in it gets tested.
- Commit small and often.

## AI usage

The point of this repo is to learn C and C++ by writing the code myself, so AI is kept out of the code entirely.

- **Used for:** documentation only, such as READMEs, the roadmap, and project descriptions.
- **Not used for:** source code, tests, build scripts, debugging fixes, or code snippets. Everything under the project folders is written, compiled, and debugged by me.

If that ever changes, this section will be updated to say so.

## Stage 1: C fundamentals

| # | Project | What it is | What I practice |
|---|---------|------------|-----------------|
| 1 | `01-resistor-calculator` | A command-line tool for resistor work. Computes voltage dividers, series and parallel combinations, and finds the nearest standard E24/E96 value for a target resistance. | Input/output, functions, basic types, loops, `math.h` |
| 2 | `02-unit-converter` | A command-line converter for engineering units (length, voltage/current/power prefixes, temperature, torque, speed, etc.), driven by a lookup table. | Structs, arrays, strings, parsing arguments, table-driven design |
| 3 | `03-csv-log-parser` | Reads a sensor measurement log in CSV format and reports min, max, mean, and standard deviation per column, with handling for malformed rows. | File I/O, pointers, dynamic memory, error handling |

## Coming later

Planned, not started:
- **Stage 2, memory and data structures:** ring buffer, dynamic array, linked list, hash map, command parser
- **Stage 3, numerical engineering:** matrix library, circuit and mechanical simulators, PID control simulation, filters and FFT
- **Stage 4, C++ proper:** classes and RAII, templates, unit-safe physical quantities, Kalman filter, unit tests
- **Stage 5, systems and protocols:** CAN frame decoder, binary protocol parser, telemetry simulator, multithreaded pipeline
- **Capstones:** flight dynamics simulator, vehicle simulator, signal analysis tool

## Repo layout

```
c-cpp-study/
├── README.md
├── 01-resistor-calculator/
├── 02-unit-converter/
└── 03-csv-log-parser/
```

## Building

Each project has its own build instructions in its README. In general:

```
gcc -Wall -Wextra -std=c11 -o <name> <source files>
```
