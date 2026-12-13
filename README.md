
# 🎮 Tic-Tac-Toe Game in C

A simple, interactive, and two-player **Tic-Tac-Toe Game** developed using the C programming language. This terminal-based game allows two players to play against each other on a 3×3 game board using "X" and "O" symbols.

The application automatically checks winning conditions, detects draws, manages player turns, and prevents players from selecting already occupied positions.

---

## 📌 Features

- 🎮 Two-player gameplay.
- 📋 Interactive 3×3 game board.
- ❌ Player 1 uses the "X" symbol.
- ⭕ Player 2 uses the "O" symbol.
- 🏆 Checks rows, columns, and diagonals for winning combinations.
- 🤝 Automatically detects draw conditions.
- 🚫 Prevents selecting already occupied positions.
- 🔄 Automatically switches between players.
- 🎯 Displays the final winner or draw result.
- 💻 Simple and user-friendly terminal interface.

---

## 🛠️ Technologies Used

| Technology / Concept | Description |
|---|---|
| C Programming | Core programming language |
| GCC Compiler | Compiling the C program |
| `stdio.h` | Standard input/output operations |
| 2D Arrays | Managing the 3×3 game board |
| Functions | Organizing game operations |
| Loops | Repeating gameplay |
| Conditional Statements | Checking game conditions |
| Switch-Case | Handling different choices |
| Recursion | Used if implemented in the game logic |
| `scanf()` | Accepting player input |

---

## 📂 Project Structure

```text
Tic-Tac-Toe/
│
├── main.c
├── README.md
└── LICENSE
```

### File Description

| File Name | Description |
|---|---|
| `main.c` | Main source code containing the complete game logic |
| `README.md` | Project documentation |
| `LICENSE` | MIT License information |

---

## ⚙️ Installation and Execution

Follow these steps to download, compile, and run the project.

### Step 1: Clone the Repository

```bash
git clone https://github.com/aasifkhancse/Tic-Tac-Toe.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Tic-Tac-Toe
```

### Step 3: Compile the C Program

Using GCC Compiler:

```bash
gcc main.c -o game
```

### Step 4: Run the Game

**Windows:**

```bash
game.exe
```

**Linux / macOS:**

```bash
./game
```

---

## 🎯 How to Play

1. Compile and run the program.
2. The game board displays positions from 1 to 9.
3. Player 1 selects a position and marks "X".
4. Player 2 selects a position and marks "O".
5. Players continue taking turns.
6. The game checks for a winner after every move.
7. The game ends when a player wins or all positions are filled.

---

## 💻 Game Board Example

```text
       TIC TAC TOE

       1 | 2 | 3
      ---|---|---
       4 | 5 | 6
      ---|---|---
       7 | 8 | 9
```

### Example Gameplay

```text
=================================
          TIC TAC TOE
=================================

Player 1: X
Player 2: O

       X | O | X
      ---|---|---
       O | X | O
      ---|---|---
       7 | 8 | X

Congratulations! Player 1 (X) Wins!
```

---

## 🏆 Winning Conditions

A player wins by placing three identical symbols in any of the following combinations:

| Winning Condition | Description |
|---|---|
| Horizontal | Three identical symbols in any row |
| Vertical | Three identical symbols in any column |
| Diagonal 1 | Three identical symbols from top-left to bottom-right |
| Diagonal 2 | Three identical symbols from top-right to bottom-left |
| Draw | All nine positions are filled without a winner |

---

## 📚 Concepts Learned

Through this project, I practiced and improved my understanding of the following C programming concepts:

| S.No. | Programming Concept | Application |
|:---:|---|---|
| 1 | 2D Arrays | Creating and managing the game board |
| 2 | Functions | Dividing game logic into separate functions |
| 3 | Function Calling | Executing different game operations |
| 4 | Loops | Repeating player turns |
| 5 | Conditional Statements | Checking winning and draw conditions |
| 6 | User Input | Accepting player positions |
| 7 | `scanf()` | Reading player input |
| 8 | Game Logic | Managing the overall gameplay |
| 9 | Input Validation | Preventing invalid and occupied positions |
| 10 | Turn Management | Switching between Player 1 and Player 2 |

---

## 🚀 Future Improvements

The following features can be added in future versions:

- [ ] Add single-player mode against the computer.
- [ ] Implement computer AI using the Minimax algorithm.
- [ ] Add difficulty levels (Easy, Medium, Hard).
- [ ] Add a score tracking system.
- [ ] Add replay functionality.
- [ ] Improve the terminal user interface.
- [ ] Add a graphical user interface (GUI).
- [ ] Add multiplayer support.

---

## ⚠️ Important Note

This is a terminal-based, two-player game. Both players must play on the same system and take turns entering their positions.

---

## 👨‍💻 Author

**Aasif Khan**

| Profile | Details |
|---|---|
| Name | Aasif Khan |
| GitHub | [@aasifkhancse](https://github.com/aasifkhancse) |
| Repository | [Tic-Tac-Toe](https://github.com/aasifkhancse/Tic-Tac-Toe) |
| Programming Language | C |

---

## 📄 License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute this project according to the license terms.

---

## ⭐ Support

If you find this project useful, please consider giving this repository a ⭐ Star on GitHub.

Your support and feedback are always appreciated!

**Thank you for visiting my project!** 😊
