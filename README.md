# PY Temperature Converter

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python: 3.x](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![CI](https://github.com/webkolog/py-temperature-converter/actions/workflows/python-tests.yml/badge.svg)](https://github.com/webkolog/py-temperature-converter/actions)

<!-- GitHub Actions Test Status Badge -->
[![Run Tests](https://github.com/webkolog/py-temperature-converter/actions/workflows/test.yml/badge.svg)](https://github.com/webkolog/py-temperature-converter/actions)

<!-- Python Version Compatibility -->
[![Python Version](https://img.shields.io/badge/python-%3E%3D%203.6-3776AB.svg)](https://www.python.org/)

<!-- License Badge -->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<!-- Latest Release -->
[![Latest Stable Version](https://img.shields.io/github/v/release/webkolog/py-temperature-converter?color=blue)](https://github.com/webkolog/py-temperature-converter/releases)

<!-- Download / Indication Badges (Optional) -->
[![Total Downloads](https://img.shields.io/github/downloads/webkolog/py-temperature-converter/total.svg)](https://github.com/webkolog/py-temperature-converter/releases)

**Version:** 1.0

**Created Date:** 2026-12-23

**Last Updated:** 2026-12-23

**Compatibility:** Python 3.x

**Created By:** Ali Candan ([@webkolog](https://github.com/webkolog))

**Website:** [http://webkolog.net](http://webkolog.net)

**Copyright:** (c) 2026 Ali Candan

**License:** MIT License ([http://mit-license.org](http://mit-license.org))

---

**PY Temperature Converter** is a lightweight Python command-line utility that converts temperature values between **Celsius (°C)** and **Fahrenheit (°F)**. It prompts the user for a numeric temperature and target/source unit, performs formula-based conversion, and handles invalid unit inputs cleanly.

## Installation

Clone the repository or download `py-temperature-converter.py` directly into your project directory:

```bash
git clone https://github.com/webkolog/py-temperature-converter.git
cd py-temperature-converter
```

## Usage

### Run the Script

Execute `py-temperature-converter.py` using Python 3:

```bash
python py-temperature-converter.py
```

### Interactive Prompts

When you run the script, it asks for two inputs:

1. `Enter temperature: ` — A numeric value (supports decimals and negative numbers via `float`).
2. `Unit (C/F): ` — Enter `C` to convert from Celsius to Fahrenheit, or `F` to convert from Fahrenheit to Celsius (case-insensitive).

```python
temp = float(input("Enter temperature: "))
unit = input("Unit (C/F): ").upper()

if unit == "C":
    print(f"{temp}℃ -> {(temp * 9 / 5) + 32:.2f}°F")
elif unit == "F":
    print(f"{temp}°F -> {(temp - 32) * 5 / 9:.2f}℃")
else:
    print("X Invalid unit")
```

### Conversion Formulas

- **Celsius to Fahrenheit:** $F = \left(C \times \frac{9}{5}\right) + 32$
- **Fahrenheit to Celsius:** $C = (F - 32) \times \frac{5}{9}$

## Example Usages

### Celsius to Fahrenheit Conversion

```text
Enter temperature: 25
Unit (C/F): c
25.0℃ -> 77.00°F
```

### Fahrenheit to Celsius Conversion

```text
Enter temperature: 68
Unit (C/F): F
68.0°F -> 20.00℃
```

### Sub-Zero Temperature Conversion

```text
Enter temperature: -40
Unit (C/F): C
-40.0℃ -> -40.00°F
```

### Invalid Unit Handling

```text
Enter temperature: 100
Unit (C/F): K
X Invalid unit
```

## Error Handling

- **Invalid Unit:** Any input other than `C` or `F` (after `.upper()`) prints `X Invalid unit` without calculating a conversion.
- **Non-Numeric Temperature:** Entering text that cannot be parsed as a floating-point number raises a `ValueError` because `float(input(...))` expects a valid number.

## Dependencies

This script uses only the Python standard library (`input()`, `float()`, `str.upper()`, and `print()`). No external packages are required.

## License

This **PY Temperature Converter** script is open-source software licensed under the [MIT license](https://mit-license.org/).

```text
MIT License

Copyright (c) 2026 Ali Candan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Contributing

Contributions are welcome! If you find any bugs or have suggestions for improvements, please `feel free to open an issue or submit a pull request on the GitHub repository.`

## Support

For any questions or support regarding the **PY Temperature Converter**, you can refer to the project's GitHub repository (`https://github.com/webkolog/py-temperature-converter`) or contact the author.
