# 06 - Expression Calculator (stretch)

A calculator that evaluates a full expression such as `2*(3+4)-sqrt(16)` with correct operator precedence and parentheses.

## Why this project

This is the hardest of the first six and the one that links them together. It builds on the basic calculator, and it introduces the data structures and parsing ideas that later stages rely on: stacks, tokens, and dynamic memory.

## Planned features

- Operators `+`, `-`, `*`, `/`, `^` with correct precedence
- Parentheses and nested parentheses
- Unary minus (`-3 + 5`)
- A few functions: `sqrt`, `sin`, `cos`, `abs`
- Reuse of the value parser with unit prefixes (`4k7 * 2`)
- Clear error messages that point to where the expression went wrong

## How it works

1. **Tokenize:** split the text into numbers, operators, parentheses, and function names.
2. **Parse:** turn the tokens into an order that respects precedence, using either the shunting-yard algorithm or recursive descent.
3. **Evaluate:** compute the result with a stack.

Each step is its own module so it can be tested separately.

## Planned usage

The exact interface may change while I build it.

```
expr "2*(3+4)"
expr "sqrt(16) + 2^3"
expr "4k7 * 2"
```

## Edge cases to handle

- Unbalanced parentheses
- Two operators in a row, or an operator at the start or end
- Division by zero inside an expression
- Unknown function names
- Very long expressions and deep nesting
- Empty input

## What I'm practicing

- Enums and structs for tokens
- Stacks, implemented by hand
- Dynamic memory with `malloc` and `free`, checked with AddressSanitizer
- Splitting a problem into stages
- Error reporting with position information

## Milestones

- [ ] Tokenizer with tests
- [ ] Evaluate expressions with `+`, `-`, `*`, `/` and precedence
- [ ] Parentheses
- [ ] Unary minus and power
- [ ] Functions
- [ ] Error messages with position
- [ ] Memory check with no leaks

## Project structure

```
06-expression-calculator/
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
