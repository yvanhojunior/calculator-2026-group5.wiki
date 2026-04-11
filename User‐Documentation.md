# User Documentation

## Overview
This calculator supports multiple number domains and is accessible 
via a web interface and a command-line interface.

## Number Domains (Yvan)

The calculator supports the following number types:

### Integer numbers
- Example: `2 + 3`, `8 / 2`

### Real numbers
- Example: `1.5 + 2.5`, `3.14 * 2.0`
- Special values: `NaN`, `+Infinity`, `-Infinity`

### Rational numbers
- Example: `1/3 + 1/6` → `1/2`
- Results are automatically reduced to their simplest form
- Mixed numbers displayed when applicable: `3/2` → `1 1/2`

### Complex numbers
- Example: `2+3i`
- Supported operations: +, -, *, /

## REST API (Franck)
The REST API allows external clients to access the calculator functionalities via HTTP endpoints.

Available endpoints:
* `GET /api/calculate?expression=...` — Evaluates an arithmetic expression (e.g., `3+4`, `2*3`)
* `POST /api/solve` — Solves a single linear equation (e.g., `{"equation": "2x + 3 = 7"}`)
* `POST /api/solve/system` — Solves a system of two equations (e.g., `{"equations": ["2x + y = 5", "x - y = 1"]}`)
* `POST /api/convert` — Converts a value between units (e.g., `{"value": 100, "from": "meters", "to": "feet"}`)
* `GET /api/currencies` — Fetches latest currency exchange rates

## Web Interface (Gilles)
The web interface ([accessible here](https://calculator-g5.alwaysdata.net/)) allows the user to perform differents actions amongst different types of calculator.\
The following calculator are available:

### Standard calculator:
Allows the user to compute basic arithmetic operations with the common operators `+`, `-`,`*`,`/`.

### Scientific calculator:
Gives more options to the user, going from basic arithmetic to more complex operations.
This mode offers the usage of complex numbers.
It is important to notice that the user is not able to correct a mistake in his input by moving the cursor. To edit its mistake, it would need to remove everything that is after the mistake.

### Linear equations:
- Allow the user to solve single linear equation (e.g., `2x + 3 = 7`).
- Also let the user enter two equations to resolve a system of equations (e.g., `2x + y = 5` and `x - y = 1`).
- The user must use `x` and `y`as input variable and use the following pattern: `ax (+by) + c = d`.
- Works with decimal numbers but not fractions.

### Unit converter:
Allows the  user to convert between different units (e.g., length, weight, temperature) by selecting the desired conversion type and inputting the value to be converted.

### Currency converter:
Works as a basic currency converter, enter an amount, select two currencies and get the conversion. Rates are updated daily.


## CLI / REPL (Franck)
The command-line interface (CLI) allows the user to evaluate arithmetic expressions directly from the terminal.

To start the CLI, run the application with the `--cli` argument:
* From IntelliJ: add `--cli` in the **Program arguments** field of the run configuration
* From terminal: `java -jar target/calculator-cucumber-0.5.0.jar --cli`

Available commands:
* `help` — displays available commands and supported operators
* `exit` or `quit` — exits the REPL

Supported operators: `+`, `-`, `*`, `/`, `^`

Examples:
* `3 + 4` `= 7`
* `(5 * 2) - 3` `= 7`
* `2 ^ 3` `= 8`
* `10 / (2 + 3)` `= 2`