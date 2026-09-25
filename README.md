# Rubik's Cube Solver

A 3×3 Rubik's Cube solver written in C++.

It models the cube three different ways and solves it with four search algorithms. The strongest of these is an **IDA\*** search guided by a precomputed **corner pattern database**.

---

## Table of contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [How a cube gets solved](#how-a-cube-gets-solved)
- [Project structure](#project-structure)
- [Components in detail](#components-in-detail)
- [Building](#building)
- [Usage](#usage)
- [Performance and limitations](#performance-and-limitations)

---

## Highlights

| | |
|---|---|
| **3 cube models** | 3D array · 1D array · 64-bit bitboard, all behind one abstract interface |
| **4 solvers** | DFS · BFS · IDDFS · IDA\*, all generic (templated) over the cube model |
| **Pattern database** | 100M corner states, 4 bits each, ~48 MB, built with BFS and loaded from disk |
| **18 moves** | `L R U D F B`, each in normal, prime (`'`) and double (`2`) form |

---

## Architecture

All three models extend the abstract `RubiksCube` class. Each solver is a template that accepts any model `T` together with its hash function `H`.

```mermaid
classDiagram
    direction TB

    class RubiksCube {
        <<abstract>>
        +getColor(face, row, col)
        +isSolved()
        +move(m) / invert(m)
        +f() u() l() r() d() b() ...
        +randomShuffleCube(n)
        +print()
        +getCornerIndex(i)
        +getCornerOrientation(i)
    }

    class RubiksCube3dArray {
        char cube[6][3][3]
    }
    class RubiksCube1dArray {
        char cube[54]
    }
    class RubiksCubeBitboard {
        uint64_t bitboard[6]
    }

    RubiksCube <|-- RubiksCube3dArray
    RubiksCube <|-- RubiksCube1dArray
    RubiksCube <|-- RubiksCubeBitboard

    class DFSSolver~T,H~
    class BFSSolver~T,H~
    class IDDFSSolver~T,H~
    class IDAstarSolver~T,H~

    IDDFSSolver ..> DFSSolver : runs with increasing depth
    IDAstarSolver --> CornerPatternDatabase : heuristic

    class PatternDatabase {
        <<abstract>>
        NibbleArray database
        +getDatabaseIndex(cube)*
        +getNumMoves(cube)
        +setNumMoves(cube, n)
        +toFile(path) / fromFile(path)
    }
    class CornerPatternDatabase {
        PermutationIndexer~8~ permIndexer
        +getDatabaseIndex(cube)
    }
    class CornerDBMaker {
        +bfsAndStore()
    }

    PatternDatabase <|-- CornerPatternDatabase
    CornerDBMaker --> CornerPatternDatabase : fills and saves
```

---

## How a cube gets solved

The program has two separate jobs:

1. **Building the database (once, offline):** fill the corner pattern database and save it to disk. The repo already includes the result.
2. **Solving (every run):** load the database and use it to guide IDA\* to the solved state.

### 1. Building the pattern database (one-time)

```mermaid
flowchart LR
    A([Solved cube]) --> B[BFS: apply all 18 moves<br/>level by level]
    B --> C[For each state reached:<br/>rank corner permutation<br/>+ corner orientation]
    C --> D[(NibbleArray<br/>index → min moves)]
    D -->|toFile| E[[Databases/cornerDepth5V1.txt<br/>~48 MB]]
```

### 2. Solving a scrambled cube

```mermaid
flowchart TD
    S([Start]) --> L[Load corner database from disk]
    L --> OK{Loaded?}
    OK -- no --> ERR([Print error and exit])
    OK -- yes --> SC[Scramble cube with random moves]
    SC --> B0[bound = 1]
    B0 --> SEARCH[Search: expand states in order of<br/>moves so far + DB estimate]
    SEARCH --> PRUNE{moves so far + estimate<br/>&gt; bound?}
    PRUNE -- yes --> NB[Skip state, remember<br/>smallest value over bound]
    PRUNE -- no --> SOLVED{Cube solved?}
    SOLVED -- no --> SEARCH
    NB --> SEARCH
    SEARCH -- nothing left to expand --> RAISE[bound = smallest value seen<br/>over the old bound]
    RAISE --> SEARCH
    SOLVED -- yes --> BT[Walk back-pointers from the<br/>solved state to the start]
    BT --> OUT([Print solved cube and move list])
```

---

## Project structure

```
rubiks-cube-solver/
│
├── main.cpp                 ▶ entry point: scrambles a cube and solves it with IDA*
├── CMakeLists.txt           ▶ build config (also passes the database path to the program)
│
├── Model/                   ── HOW THE CUBE IS STORED ──────────────────────────
│   ├── RubiksCube.h/.cpp        abstract base: moves, print, shuffle, corner helpers
│   ├── RubiksCube3dArray.cpp    cube as char[6][3][3]          + Hash3d
│   ├── RubiksCube1dArray.cpp    cube as char[54]               + Hash1d
│   └── RubiksCubeBitboard.cpp   cube as 6 × uint64_t           + HashBitboard
│
├── Solver/                  ── HOW THE CUBE IS SOLVED ──────────────────────────
│   ├── DFSSolver.h              depth-first search up to a max depth
│   ├── BFSSolver.h              breadth-first search (shortest solution)
│   ├── IDDFSSolver.h            iterative deepening DFS (shortest, low memory)
│   └── IDAstarSolver.h          IDA* with the corner database as heuristic
│
├── PatternDatabases/        ── THE HEURISTIC ───────────────────────────────────
│   ├── PatternDatabase.h/.cpp   generic database: get/set moves, save/load file
│   ├── CornerPatternDatabase.*  maps a cube to an index via its 8 corners
│   ├── CornerDBMaker.*          builds the corner database with BFS
│   ├── PermutationIndexer.h     ranks a permutation to a unique number
│   ├── NibbleArray.*            packed array: 2 values per byte
│   └── math.*                   factorial / combinations helpers
│
└── Databases/               ── PRECOMPUTED DATA ────────────────────────────────
    └── cornerDepth5V1.txt       corner database (binary, ~48 MB)
```

Dependencies only point one way:

```mermaid
flowchart LR
    main[main.cpp] --> Solver
    Solver --> Model
    Solver --> PatternDatabases
    PatternDatabases --> Model
    PatternDatabases -.loads.-> Databases[(Databases/)]
```

---

## Components in detail

### Cube models (`Model/`)

Each model implements `getColor`, `isSolved` and the 18 moves. The base class builds `print()`, `move`/`invert`, `randomShuffleCube` and the corner helpers on top of them.

| Model | Storage | Idea |
|---|---|---|
| `RubiksCube3dArray` | `char[6][3][3]` | Mirrors the physical cube, so it's the easiest to read |
| `RubiksCube1dArray` | `char[54]` | The same layout flattened, with index math in place of nested arrays |
| `RubiksCubeBitboard` | `uint64_t[6]` | Each face is one integer (8 stickers × 8 bits), and turning a face is a bit rotation |

`print()` lays the cube out flat:

```
        U
    L   F   R   B
        D
```

### Solvers (`Solver/`)

| Solver | Strategy | Shortest solution? | Memory |
|---|---|---|---|
| `DFSSolver` | Try moves depth-first up to a max depth (default 8) | ❌ | Low |
| `BFSSolver` | Explore level by level, keeping back-pointers | ✅ | Very high |
| `IDDFSSolver` | Run DFS with depth limit 1, 2, 3, … | ✅ | Low |
| `IDAstarSolver` | Search guided by `moves so far + database estimate`, raising the bound each round | ✅ | High in this implementation (see [limitations](#performance-and-limitations)) |

### Corner pattern database (`PatternDatabases/`)

- **What it stores:** for every arrangement of the 8 corners, the minimum number of moves needed to solve those corners.
- **Size:** 8! permutations × 3⁷ orientations = 88,179,840 real states, at 4 bits per entry. The code reserves 100,179,840 slots, which is ~48 MB on disk.
- **Indexing:** `PermutationIndexer` turns the corner order into a number (a Lehmer code). The twists of 7 corners become a base-3 number (the 8th corner's twist follows from the other 7). The two combine into a single index.
- **Why it works as a heuristic:** solving the whole cube can never take fewer moves than solving just its corners. So the stored value never overestimates, which is what IDA\* needs to find the shortest solution.

---

## Building

> The code includes `<bits/stdc++.h>`, so it needs **GCC**. Apple Clang doesn't provide that header.

**Linux / Windows (MinGW):**
```bash
cmake -S . -B build
cmake --build build
```

**macOS** (install GCC with Homebrew and point CMake to it):
```bash
brew install gcc
cmake -S . -B build -DCMAKE_CXX_COMPILER=g++-14   # use the version Homebrew installed
cmake --build build
```

Requires CMake ≥ 3.20 and C++14.

---

## Usage

```bash
./build/rubiks_cube_solver
```

The program:
1. Loads `Databases/cornerDepth5V1.txt`. CMake gives the program the file's full path, so it works whichever directory you run it from.
2. Scrambles a bitboard cube with 13 random moves and prints the cube and the scramble.
3. Solves it with IDA\* and prints the solved cube and the solution.

`main.cpp` also contains commented-out demos for each model and for the DFS, BFS and IDDFS solvers. Uncomment one to try it.

### Using the solver in code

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

---

## Performance and limitations

These were measured with IDA\* on non-cancelling random scrambles. Every solution was checked by applying it to the scrambled cube.

| Scramble length | Result | Time | Peak memory |
|---|---|---|---|
| 8 moves | Solved (8 moves) | 0.02 s | 0.1 GB |
| 10 moves | Solved (10 moves) | 0.03 s | 0.1 GB |
| 12 moves | Solved (12 moves) | 4 s | 1.5 GB |
| 14 moves | Not finished after 2.5 min | – | still growing |

A fully scrambled cube is typically 18–20 moves from solved, so it's currently **beyond this solver's reach**. Two reasons:

- **Limited heuristic:** the database only covers corners, which caps its estimates at about 8–9 moves.
- **Memory use:** the IDA\* implementation keeps a `visited` map of every state it has seen. A classic IDA\* uses depth-first search with almost no memory.

Also, `randomShuffleCube` doesn't prevent moves that cancel each other (e.g. `F F'`), so the 13-move demo scramble in `main.cpp` is usually much shorter in practice.

### Possible improvements

- Let the user enter a scramble (e.g. `R U R' U' F2`).
- Make IDA\* a true depth-first search with constant memory.
- Add edge pattern databases for a stronger heuristic.
- Add Kociemba's two-phase algorithm to solve any scramble in under a second.
- Replace `<bits/stdc++.h>` with standard headers so it builds with Clang.
