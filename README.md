# ♟️ TakesTakes

> A C++ chess engine built for learning, analysis, and mastery — from opening theory to endgame precision.

---

## Overview

**TakesTakes** is a personal chess engine and training tool written in C++ with an SFML-powered graphical interface. It is designed not just to play chess, but to **teach it** — helping you explore opening variations, spot tactical patterns in the middlegame, and play endgames with accuracy.

Think of it as a lightweight, hackable Stockfish built from the ground up, one layer at a time.

---

## Goals

- ♟️ **Openings** — Load and navigate opening theory via a polyglot opening book
- ⚔️ **Middlegame Tactics** — Engine-backed analysis to explore variations and candidate moves
- 🏁 **Endgame Accuracy** — Endgame tablebase integration for perfect play from known positions
- 🖥️ **Clean UI** — Visual chessboard rendered with SFML; intuitive and distraction-free
- 📚 **Learning-First** — Codebase written to be readable and educational, not just fast

---

## Tech Stack

| Layer | Technology |
|---|---|
| Engine Core | C++17 |
| GUI / Rendering | SFML 2.6 |
| Build System | CMake |
| Opening Book | Polyglot `.bin` format |
| Endgame Tables | Syzygy Tablebases (planned) |
| Testing | Perft test suite |

---

## Architecture

```
TakeTakes/
│
├── src/
│   ├── board/          # Board representation (8x8 array → bitboards)
│   ├── moves/          # Move generation, validation, special moves
│   ├── engine/         # Search (Minimax + Alpha-Beta), Evaluation
│   ├── openings/       # Opening book loader and navigator
│   ├── ui/             # SFML rendering, event handling, board UI
│   └── main.cpp
│
├── assets/
│   ├── pieces/         # SVG / PNG chess piece sprites
│   └── fonts/          # UI fonts
│
├── books/
│   └── opening.bin     # Polyglot opening book
│
├── tests/
│   └── perft/          # Perft test positions for move generation validation
│
├── CMakeLists.txt
└── README.md
```

---

## Development Roadmap

### Phase 1 — Board & UI Foundation
- [x] Project setup (CMake + SFML)
- [ ] 8x8 board representation in C++
- [ ] Piece rendering on SFML canvas
- [ ] Legal move generation (pawns, knights, bishops, rooks, queens, king)
- [ ] Special moves: castling, en passant, promotion
- [ ] Perft tests to validate move generation

### Phase 2 — Engine Core
- [ ] Random move AI (baseline)
- [ ] Minimax search algorithm
- [ ] Alpha-Beta pruning
- [ ] Basic evaluation (material count + piece-square tables)
- [ ] Move ordering (improves pruning efficiency)
- [ ] Iterative deepening

### Phase 3 — Chess Intelligence
- [ ] Polyglot opening book integration
- [ ] Variation explorer (show top N engine lines)
- [ ] Tactical pattern hints (pins, forks, skewers)
- [ ] Syzygy endgame tablebase integration
- [ ] Game analysis mode (annotate your own games)

### Phase 4 — Training Features
- [ ] Position editor / FEN input
- [ ] Puzzle mode (load and solve tactical puzzles)
- [ ] Move accuracy scoring
- [ ] Opening drill mode

---

## Building from Source

### Prerequisites
- C++17 compiler (GCC 11+ / Clang 14+ / MSVC 2022)
- CMake 3.20+
- SFML 2.6

### Linux / macOS
```bash
# Install SFML (Ubuntu example)
sudo apt install libsfml-dev

# Clone and build
git clone https://github.com/yourusername/TakeTakes.git
cd TakeTakes
mkdir build && cd build
cmake ..
make -j$(nproc)
./TakeTakes
```

### Windows (MSVC)
```bash
git clone https://github.com/yourusername/TakeTakes.git
cd TakeTakes
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022"
cmake --build . --config Release
```

---

## Key Concepts (Learning Notes)

This project is also a personal learning journal for C++. Key concepts explored:

- **OOP in C++** — classes for `Board`, `Piece`, `Move`, `Engine`
- **Bitboards** — using 64-bit integers to represent board state efficiently
- **Recursion & Game Trees** — Minimax as recursive tree search
- **Alpha-Beta Pruning** — pruning branches that can't affect the outcome
- **File I/O** — loading opening books and tablebase files
- **SFML Event Loop** — GUI architecture, input handling, rendering pipeline

---

## Resources

| Resource | Link |
|---|---|
| Chess Programming Wiki | [chessprogramming.org](https://www.chessprogramming.org) |
| SFML Documentation | [sfml-dev.org/documentation](https://sfml-dev.org/documentation) |
| Polyglot Opening Format | [chessprogramming.org/Polyglot](https://www.chessprogramming.org/Polyglot) |
| Syzygy Tablebases | [github.com/syzygy1/tb](https://github.com/syzygy1/tb) |
| Bluefever Software (YouTube) | Chess Engine in C series |

---

## License

MIT License — free to use, study, and modify.

---

*Built move by move. ♟️*
