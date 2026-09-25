# Rubik's Cube Solver

A 3×3 Rubik's Cube solver written in C++. It has three interchangeable cube representations, four search-based solvers, and an IDA* solver guided by a precomputed corner pattern database.

## Features

- **Three cube models** share one abstract `RubiksCube` interface:
  - `RubiksCube3dArray` stores the cube as a `[6][3][3]` array of colors.
  - `RubiksCube1dArray` stores the same state in a flat 54-cell array.
  - `RubiksCubeBitboard` packs each face into a `uint64_t`. It's the fastest model, and the pattern database uses it.
- **All 18 face turns**: `F U L D R B`, each in normal, prime (`'`) and double (`2`) form.
- **Four solvers**, all templated over the cube model and its hash function:
  | Solver | Strategy | Notes |
  |---|---|---|
  | `DFSSolver` | Depth-first search | Searches to a fixed maximum depth (default 8) |
  | `BFSSolver` | Breadth-first search | Finds optimal solutions but uses a lot of memory |
  | `IDDFSSolver` | Iterative-deepening DFS | Finds optimal solutions using little memory (default max depth 7) |
  | `IDAstarSolver` | Iterative-deepening A* | Uses the corner pattern database as its heuristic and handles much deeper scrambles |
- **Corner pattern database**: a lookup table that stores how many moves each corner configuration needs to be solved, packed at 4 bits per entry.

## Project structure

```
.
├── CMakeLists.txt
├── main.cpp                       # Entry point: scramble a cube and solve it with IDA*
├── Model/
│   ├── RubiksCube.h / .cpp        # Abstract base class: moves, printing, shuffling, corner helpers
│   ├── RubiksCube3dArray.cpp      # 3D array model + Hash3d
│   ├── RubiksCube1dArray.cpp      # 1D array model + Hash1d
│   └── RubiksCubeBitboard.cpp     # Bitboard model + HashBitboard
├── Solver/
│   ├── DFSSolver.h
│   ├── BFSSolver.h
│   ├── IDDFSSolver.h
│   └── IDAstarSolver.h
├── PatternDatabases/
│   ├── PatternDatabase.h / .cpp   # Generic nibble-backed pattern database with file I/O
│   ├── CornerPatternDatabase.*    # Indexes the cube by corner permutation × orientation
│   ├── CornerDBMaker.*            # Builds the corner database with BFS and writes it to disk
│   ├── PermutationIndexer.h       # Ranks permutations (Lehmer code)
│   ├── NibbleArray.*              # Array that stores 4 bits per entry
│   └── math.*                     # Factorial / combination helpers
└── Databases/
    └── cornerDepth5V1.txt         # Precomputed corner pattern database (~48 MB binary)
```

## How it works

### Cube representation
Each model implements `getColor`, `isSolved` and the 18 moves. The base class provides `print()` on top of these, along with `randomShuffleCube(n)`, `move`/`invert` and the corner helpers. `print()` draws the cube flat, with Up on top, Left/Front/Right/Back across the middle, and Down at the bottom.

### Corner pattern database
The 8 corners can be in 8! = 40,320 permutations. Seven of them can each twist 3 ways, and the eighth is then fixed, giving 3⁷ = 2,187 orientations. Each configuration gets an index from its permutation rank (via `PermutationIndexer`) and its orientation number. The value stored at that index is the minimum number of moves needed to solve the corners, kept in a `NibbleArray` at 4 bits per entry.

`CornerDBMaker` runs a BFS outward from the solved cube and writes the table to disk as raw binary. Every move sequence needs at least as many moves as solving its corners alone, so this value is an admissible heuristic for IDA*.

### IDA* search
`IDAstarSolver` loads the database from disk. It then runs repeated best-first searches, each bounded by `depth + heuristic`, and raises the bound to the smallest value that went over it until it reaches a solved state. After that it follows back-pointers from the solved state to rebuild the move sequence.

## Building

The code includes `<bits/stdc++.h>`, so it needs **GCC**. Apple Clang doesn't provide that header.

**Linux / Windows (MinGW):**
```bash
cmake -S . -B build
cmake --build build
```

**macOS:** install GCC with Homebrew and point CMake to it:
```bash
brew install gcc
cmake -S . -B build -DCMAKE_CXX_COMPILER=g++-14   # use the version Homebrew installed
cmake --build build
```

Requires CMake ≥ 3.20 and C++14.

## Usage

1. The precomputed database (`Databases/cornerDepth5V1.txt`) is part of the repo. CMake passes its absolute path to the program, so it loads correctly whichever directory you run the program from.
2. Build, then run the program:
   ```bash
   ./build/rubiks_cube_solver
   ```
   It scrambles a bitboard cube with 13 random moves, prints the cube and the scramble, solves it with IDA*, and prints the solved cube and the solution moves.

`main.cpp` also contains commented-out examples for each model and for the DFS, BFS and IDDFS solvers, plus database tests. Uncomment a section to try it.

### Example

```cpp
RubiksCubeBitboard cube;
auto scramble = cube.randomShuffleCube(8);

IDAstarSolver<RubiksCubeBitboard, HashBitboard> solver(cube, "Databases/cornerDepth5V1.txt");
auto solution = solver.solve();

for (auto m : solution) cout << RubiksCube::getMove(m) << " ";
```

### Regenerating the pattern database

```cpp
CornerDBMaker dbMaker("Databases/cornerDepth5V1.txt", 0x99);
dbMaker.bfsAndStore();
```
