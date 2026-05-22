# TakesTakes ♟️

A personal chess engine written in C++ with an SFML graphical interface. Built to play, analyse, and train — covering openings, middlegame tactics, and endgame accuracy.

---

## What it does

- **Opening guidance** — navigates theory via a Polyglot opening book
- **Tactical analysis** — Alpha-Beta search explores variations and candidate moves at depth
- **Endgame precision** — Syzygy tablebase integration for perfect play in known endings
- **Clean board UI** — rendered with SFML; minimal and functional

---

## Tech Stack

| Layer | Technology |
|---|---|
| Engine | C++17 |
| GUI | SFML 2.6 |
| Build | CMake 3.20+ |
| Opening Book | Polyglot `.bin` |
| Endgame Tables | Syzygy Tablebases |
| Validation | Perft test suite |

---

## Project Structure

```
taketakes/
├── src/
│   ├── board/        # Board representation and state
│   ├── moves/        # Move generation and validation
│   ├── engine/       # Search, evaluation, move ordering
│   ├── openings/     # Opening book loader
│   ├── ui/           # SFML rendering and input handling
│   └── main.cpp
├── assets/
│   ├── pieces/       # Piece sprites
│   └── fonts/
├── books/
│   └── opening.bin
├── tests/
│   └── perft/
├── CMakeLists.txt
└── README.md
```

---


## Build

**Prerequisites:** C++17 compiler, CMake 3.20+, SFML 2.6

```bash
# Linux / macOS
sudo apt install libsfml-dev       # Ubuntu
git clone https://github.com/yourusername/takestakes.git
cd takestakes && mkdir build && cd build
cmake .. && make -j$(nproc)
./takestakes
```

```bash
# Windows (MSVC)
cmake .. -G "Visual Studio 17 2022"
cmake --build . --config Release
```

---

## License

MIT
