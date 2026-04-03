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
*To be completed by Franck.*

## Web Interface (Gilles)
The web interface allows the user to perform differents actions amongst different types of calculator.\
The following calculator are available:
- Standard calculator: Allows the user to perform basic arithmetic operations such as `+`, `-`,`*`,`/`
- Scientific calculator: Gives more options to the user, going from basic arithmetic to more complex functions like trigonometry, logarithms, etc.
This mode is ideal for users who need advanced mathematical capabilities.
- Linear equations: Solve single or systems of linear equations (e.g., `2x + 3y = 5`).
- Unit converter: Allows the  user to convert between different units (e.g., length, weight, temperature) by selecting the desired conversion type and inputting the value to be converted.

## CLI / REPL (Franck)
*To be completed by Franck.*