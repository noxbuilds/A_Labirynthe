# A_Labyrinthe

A maze solver developed in C using recursion and the backtracking algorithm.

## Description

This project reads a maze from a text file, validates its structure, and searches for a path from the entrance to the exit.

## Concepts learned

- Recursion
- Backtracking
- Two-dimensional arrays
- File handling in C
- Input validation

## Symbols

| Symbol | Meaning |
|---|---|
| `#` | Wall |
| `.` | Walkable path |
| `E` | Entrance |
| `S` | Exit |
| `*` | Solution path |

## Compilation

```bash
make
```

## Execution

```bash
./labyrinthe labyrinthes/labyrinthe1.txt
```

## Project structure

```text
A_Labyrinthe/
├── Makefile
├── labyrinthe.h
├── main.c
├── parse_labyrinthe.c
├── resoudre.c
└── labyrinthes/
    └── labyrinthe1.txt
```

## Author

**noxbuilds**


