# Puzzle-Rearrangement-Game
mini project 
# 🧩 Puzzle Rearrangement Game

A Python mini-project that demonstrates logical thinking, problem-solving, and grid-based puzzle mechanics.

## 📌 Overview

The Puzzle Rearrangement Game is a classic sliding puzzle consisting of a 4×4 grid with numbered tiles from 1 to 15 and one empty space.

The goal is to rearrange the shuffled tiles into the correct numerical order.

---

## 🎯 Objectives

- Develop logical thinking
- Practice Python fundamentals
- Understand grid-based layouts
- Learn problem-solving techniques

---

## 🚀 Features

- 4×4 Puzzle Grid
- Random Tile Shuffling
- Move Validation
- Move Counter
- Win Detection
- Console-Based Gameplay
- Exception Handling

---

## 🛠 Technologies Used

- Python 3

---

## 📚 Concepts Used

- Variables
- Lists
- Functions
- Loops
- Conditional Statements
- Exception Handling
- Logic Building

---

## ▶️ Run the Project

```bash
python puzzle_game.py
```

---

## 📂 Project Structure

```text
Puzzle-Rearrangement-Game/
│
├── README.md
├── puzzle_game.py
├── requirements.txt
└── screenshots/
```

---

## 🔮 Future Enhancements

- GUI using Tkinter
- Image Puzzle Support
- Difficulty Levels
- Timer
- Scoreboard
- Save/Load Feature

---

## 👨‍💻 Author

Akhil

B.Tech Mini Project               import random

solved = [1, 2, 3, 4,
          5, 6, 7, 8,
          9, 10, 11, 12,
          13, 14, 15, 0]

tiles = solved.copy()
random.shuffle(tiles)

moves = 0


def display_board(board):
    print("\nPuzzle Board")
    print("-" * 25)

    for i in range(0, 16, 4):
        row = board[i:i + 4]

        for item in row:
            if item == 0:
                print(" ", end="\t")
            else:
                print(item, end="\t")

        print()

    print("-" * 25)


def is_valid_move(tile_index, empty_index):
    valid_moves = [
        empty_index - 1,
        empty_index + 1,
        empty_index - 4,
        empty_index + 4
    ]

    return tile_index in valid_moves


def move_tile(board, tile):
    global moves

    if tile not in board:
        print("Invalid Tile Number!")
        return

    tile_index = board.index(tile)
    empty_index = board.index(0)

    if is_valid_move(tile_index, empty_index):
        board[tile_index], board[empty_index] = (
            board[empty_index],
            board[tile_index]
        )
        moves += 1
    else:
        print("Move Not Allowed!")


def check_win(board):
    return board == solved


while True:

    display_board(tiles)

    print("Moves:", moves)

    if check_win(tiles):
        print("\n🎉 Congratulations!")
        print("Puzzle Solved Successfully!")
        break

    try:
        choice = int(input("Enter tile number to move: "))
        move_tile(tiles, choice)

    except ValueError:
        print("Please enter a valid number.")
