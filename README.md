# Rubik's Cube Solver

A C++20 implementation of a 3x3 Rubik's Cube with multiple cube representations and search-based solving algorithms. The project is designed for experimenting with cube modelling, state traversal, hashing, and heuristic search.

## Features

- Three cube representations:
  - 3D array
  - 1D array
  - Bitboard
- All 18 standard face moves, including clockwise, counter-clockwise, and double turns
- Random cube shuffling
- Planar console visualization of the cube
- Multiple solving strategies:
  - Depth-First Search (DFS)
  - Breadth-First Search (BFS)
  - Iterative Deepening DFS (IDDFS)
  - IDA* with a corner pattern database
- Custom hashing for efficient state lookup

## Project Structure

```text
RubikCubeSolver/
├── Model/                 Cube interfaces and representations
├── PatternDatabases/      Corner pattern database utilities
├── Solvers/               DFS, BFS, IDDFS, and IDA* solvers
├── CMakeLists.txt         CMake build configuration
└── main.cpp               Demo and solver experiments
```

## Requirements

- A C++20-compatible compiler such as GCC, Clang, or MSVC
- CMake 4.2 or newer when using the included CMake configuration

No API key, account, authentication, or external service is required.

## Build and Run

### Using CMake

```bash
cmake -S . -B build
cmake --build build
```

Run the generated executable:

```bash
./build/RubikCubeSolver
```

On Windows with a multi-configuration generator, the executable may be located at `build/Debug/RubikCubeSolver.exe`.

### Quick GCC Build

The default demo can also be compiled directly:

```bash
g++ main.cpp Model/GenericRubikCube.cpp -std=c++20 -O2 -o RubikCubeSolver
./RubikCubeSolver
```

On Windows, run `RubikCubeSolver.exe` after compilation.

## Trying the Solvers

The default program prints a solved cube. `main.cpp` also contains commented examples for DFS, BFS, IDDFS, IDA*, cube moves, shuffling, and pattern-database generation. Uncomment one example at a time, rebuild, and run it.

For a solver check:

1. Create a cube using one of the available representations.
2. Shuffle it with a small number of moves.
3. Pass it to a compatible solver.
4. Confirm that the returned cube reports `isSolved()` and inspect the printed move sequence.

DFS and BFS grow quickly as shuffle depth increases. Start with small shuffles before testing deeper searches.

## Current Status

The default console demo compiles and prints a solved cube. The compiler may report warnings in `Model/GenericRubikCube.cpp` because several switch-based functions do not have a final fallback return.

## Maintainer

**Biswajeet2004** — student implementation and repository maintainer.
