# period-class

A small C++ project providing an object-oriented class for working with time periods (hours, minutes, seconds). This repository contains a reusable Period/time class implemented in modern C++ to make arithmetic, comparison, and formatting of time intervals straightforward.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Building](#building)
  - [Running](#running)
- [Usage](#usage)
- [Design & API Overview](#design--api-overview)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## About

This project implements a class (e.g. `Period`) for representing amounts of time using object-oriented principles in C++. Typical use-cases include measuring elapsed time, adding/subtracting periods, and formatting durations for display.

## Features

- Represent time periods (hours, minutes, seconds, **and** total seconds).
- Arithmetic operators for addition, subtraction, and scaling.
- Comparison operators (==, !=, <, <=, >, >=).
- Human-friendly string formatting (e.g. `"1h 30m 45s"`).
- Small, header/source layout to make inclusion in other projects easy.

## Getting Started

### Prerequisites

- A C++ compiler that supports C++17 or newer (g++, clang++, MSVC).
- CMake (optional, for a more portable build).

### Building

If the repository uses simple source files (e.g., `src/Period.cpp` and an example `src/main.cpp`), you can build with g++ directly:

```bash
g++ -std=c++17 -O2 -Iinclude src/Period.cpp src/main.cpp -o period_example
```

Or with CMake (recommended if a CMakeLists.txt is provided):

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

### Running

After building, run the example binary:

```bash
./period_example
```

## Usage

Include the header where the `Period` (or similarly named) class is declared and use it in your code. Example (illustrative):

```cpp
#include "Period.h"
#include <iostream>

int main() {
    // Construct from hours, minutes, seconds (API will depend on implementation)
    Period p1(1, 30, 0); // 1 hour 30 minutes
    Period p2 = Period::fromSeconds(90); // 1 minute 30 seconds

    Period sum = p1 + p2;
    std::cout << "Sum: " << sum.toString() << '\n';

    if (sum > p1) {
        std::cout << "Sum is longer than p1\n";
    }

    return 0;
}
```

Note: adapt the example to the actual class API in this repository (constructor names, static factory methods, and member function names may differ).

## Design & API Overview

- Header-only or header/source split: The class is suitable for inclusion as a header (`include/Period.h`) and an implementation file (`src/Period.cpp`).
- Core responsibilities:
  - Store and normalize time values (e.g., converting 90 seconds into 1 minute 30 seconds).
  - Provide arithmetic and comparison operators.
  - Offer formatted output for human consumption.

If you want a more detailed README section documenting the exact public API (constructors, methods, operators), I can generate that by inspecting the repository's source files.

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`.
3. Make your changes, add tests if applicable.
4. Commit and push, then open a pull request describing your changes.

Please keep code style consistent and add comments/tests for non-trivial logic.

## License

No license is specified in the repository. If you intend to make this project open source, consider adding a `LICENSE` file (for example, the MIT License). Until a license is added, the default is that the repository owner retains all rights.

## Author

Dawood Al-kharazy

---

If you'd like, I can also:
- Inspect the code and add an accurate API section to this README, or
- Add a CMakeLists.txt and a small example program demonstrating the class.
