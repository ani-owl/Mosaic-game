# Mosaic 99

Mosaic 99 is a C implementation of a Mosaic/Fill-a-Pix-style logic puzzle. The
board is a grid of numbered and initially empty squares. The player fills each
square with black or white; each number specifies the required number of black
cells in that square's neighborhood.

The project includes a reusable game engine, a constraint-checking system,
backtracking solver, random puzzle generator, save/load support, and three
playable interfaces:

- an SDL2 graphical desktop interface;
- a terminal interface;
- a browser interface backed by WebAssembly.

## Table of Contents

- [How to Play](#how-to-play)
- [Features](#features)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Build and Test](#build-and-test)
- [Running the Game](#running-the-game)
- [Solver Commands](#solver-commands)
- [Game File Format](#game-file-format)
- [Web Version](#web-version)
- [Tests](#tests)
- [Authors](#authors)
- [License](#license)

## How to Play

- Each square can be **empty**, **white**, or **black**.
- A numbered square stores a constraint: it must have exactly that number of
  black squares in its neighborhood.
- A constrained square becomes satisfied only when every empty square in its
  neighborhood is filled and the number of black neighbors matches the
  constraint.
- An empty square with no constraint is satisfied when no empty square remains
  in its neighborhood.
- A square becomes an error if its constraint can no longer be met.
- The puzzle is won when every square is either satisfied or unconstrained and
  none of its squares are empty.

## Features

- Configurable board dimensions and row-major grid representation.
- Three cell states: empty, white, and black.
- Constraints from `0` to `9`, plus unconstrained squares.
- Four neighborhood modes:
  - `FULL`: all nine directions, including the current square;
  - `ORTHO`: the four orthogonal directions and the current square;
  - `FULL_EXCLUDE`: all eight surrounding squares, excluding the current square;
  - `ORTHO_EXCLUDE`: the four orthogonal neighbors, excluding the current square.
- Optional wrapped edges, so neighboring coordinates can wrap across the
  boundaries of the board.
- Real-time calculation of each square's `SATISFIED`, `UNSATISFIED`, or `ERROR`
  status.
- Undo and redo histories implemented with custom linked queues.
- Restart, copy, equality comparison, and complete game-state cleanup.
- Save and load support using a compact text format.
- Random puzzle generation with configurable:
  - row count;
  - column count;
  - wrapping mode;
  - neighborhood mode;
  - black-square ratio;
  - constraint density.
- Constraint-aware backtracking solver that:
  - finds the first solution;
  - prunes invalid partial combinations;
  - counts all solutions;
  - restores the original game state after counting or failed solving.
- SDL2 graphical interface with responsive grid sizing, buttons, textures,
  constraint text, error colors, and a win message.
- Terminal interface with coordinate-based commands.
- Emscripten/WebAssembly browser build exposing the C engine to JavaScript.
- CMake build configuration and CTest unit-test registration.

## Project Structure

| Path | Purpose |
| --- | --- |
| `game.c`, `game.h` | Core grid state, cells, constraints, status, moves, and win detection |
| `game_ext.c`, `game_ext.h` | Custom dimensions, wrapping, neighborhood modes, undo, and redo |
| `game_aux.c`, `game_aux.h` | Default boards and text rendering helpers |
| `game_tools.c`, `game_tools.h` | File loading/saving and puzzle solving |
| `game_random.c`, `game_random.h` | Random puzzle generation |
| `game_private.c`, `game_private.h` | Internal move and string conversion helpers |
| `queue.c`, `queue.h` | Generic doubly linked queue used for move history |
| `game_struct.h` | Internal game and move structures |
| `game_text.c` | Terminal interface |
| `game_sdl.c`, `model.c`, `model.h` | SDL2 graphical interface |
| `game_solve.c` | Solver command-line executable |
| `game_test_*.c` | C unit-test executables |
| `make-game-web/` | Browser HTML/CSS/JavaScript, WebAssembly, and Emscripten wrapper |
| `default.txt`, `solution.txt`, `save.txt` | Example and data files |

## Requirements

- A C99 compiler
- CMake
- SDL2
- SDL2_image
- SDL2_ttf
- Python 3, only for serving the browser build locally

The CMake configuration also references `sdl2.cmake`, which is used to locate
SDL2 include directories and libraries. Add that module or replace the SDL2
configuration block with the SDL2 discovery method used by your environment
before building the graphical interface.

## Build and Test

```sh
git clone https://github.com/ani-owl/Mosaic-game.git
cd Mosaic-game

cmake -S . -B build
cmake --build build
```

Run all registered CTest unit tests:

```sh
ctest --test-dir build --output-on-failure
```

Debug builds include coverage instrumentation through `--coverage`. Release
builds use optimization and disable assertions with `-DNDEBUG`.

## Running the Game

### SDL2 graphical interface

Run the default 5-by-5 board:

```sh
./build/game_sdl
```

Load a board and choose its save destination:

```sh
./build/game_sdl data/default.txt data/save.txt
```

The graphical interface supports:

- clicking a square to cycle it from empty to white, black, and back to empty;
- undoing and redoing moves;
- restarting the game;
- automatically solving the board;
- generating a random board;
- saving the current state;
- exiting with the **Quit** button or `Esc`;
- displaying red squares for cell states that are no longer valid;
- displaying `You have won!` when the board is solved.

If no save filename is supplied, the SDL2 interface writes to `save.txt`.

### Terminal interface

```sh
./build/game_text
```

Load a game file directly:

```sh
./build/game_text data/default.txt
```

Available commands:

| Command | Action |
| --- | --- |
| `w i j` | Set square `(i, j)` to white |
| `b i j` | Set square `(i, j)` to black |
| `e i j` | Set square `(i, j)` to empty |
| `z` | Undo the last move |
| `y` | Redo the last undone move |
| `r` | Restart the game |
| `s filename` | Save the current game |
| `h` | Display command help |
| `q` | Quit |

The terminal prints the board and highlights rows and columns containing
squares in an error state.

## Solver Commands

The solver executable accepts an input game file and optional output file.

Find and print the first solution:

```sh
./build/game_solve -s data/default.txt
```

Find the solution and save it to a file:

```sh
./build/game_solve -s data/default.txt solution.txt
```

Count solutions and print the result:

```sh
./build/game_solve -c data/default.txt
```

Count solutions and write the result to a file:

```sh
./build/game_solve -c data/default.txt solution_count.txt
```

## Game File Format

A game file begins with four unsigned integers:

```text
<rows> <columns> <wrapping> <neighborhood>
```

- `wrapping`: `0` for no wrapping, `1` for wrapped edges.
- `neighborhood`: `0` for `FULL`, `1` for `ORTHO`, `2` for
  `FULL_EXCLUDE`, or `3` for `ORTHO_EXCLUDE`.

Each following row contains one character pair per square:

```text
<constraint><cell>
```

Constraint characters:

- `-` for unconstrained;
- `0` through `9` for a numbered constraint.

Cell characters:

- `e` for empty;
- `w` for white;
- `b` for black.

Example:

```text
5 5 0 0
-e-e-e-e-e
...
```

The complete saved format is one row of text per board row.

## Web Version

The prebuilt browser assets are in `make-game-web/`. The C engine is compiled to
WebAssembly and connected to JavaScript through Emscripten bindings.

Serve the directory over HTTP:

```sh
python3 -m http.server 8000 --directory make-game-web
```

Then open <http://localhost:8000/game.html>.

The browser interface exposes Undo, Redo, Restart, Solve, and Random controls,
plus clickable canvas cells. It uses the default Mosaic board and a C
`game_random()` binding for generating a random 5-by-5 board.

## Tests

The project registers C unit-test executables with CTest. The tests cover,
among other behaviors:

- creating, copying, comparing, loading, and saving games;
- default boards and default solutions;
- restarting and deleting games;
- reading and setting constraints;
- reading and changing cell colors;
- neighbor counts and wrapping coordinates;
- square status and win detection;
- undo and redo;
- solution finding and solution counting;
- grid dimensions and neighborhood options.

Test target names are registered in `CMakeLists.txt` and can be listed with:

```sh
ctest --test-dir build -N
```

## Authors

- Anissa Hadj Amar
- Nikita Semenov
- Irina Kozak

## License

See [LICENSE](LICENSE).
