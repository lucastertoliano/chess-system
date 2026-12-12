# ♟️ Chess System

A two-player chess game for the terminal, written in Java with a focus on Object-Oriented Programming.

## Features

- Movement of all pieces, with possible moves highlighted
- Turn control and list of captured pieces
- Check and checkmate detection
- Special moves: castling, en passant and promotion
- Handling of invalid input and illegal moves

## Getting started

Requirements: JDK 21 and a terminal with color support (IntelliJ, Git Bash, PowerShell or Command Prompt).

### Using an IDE (IntelliJ IDEA)

1. Clone the repository and open the folder in IntelliJ
2. Make sure `src` is marked as the Sources Root and the project SDK is JDK 21
3. Run the `main` method in `src/application/Program.java`

### Using the terminal

```bash
git clone https://github.com/lucastertoliano/chess-system.git
cd chess-system
javac -d out -sourcepath src src/application/Program.java
java -cp out application.Program
```

## How to play

Enter the source square (`Source`) and then the target square (`Target`), for example `e2` and `e4`.

| Letter | Piece | Letter | Piece |
|---|---|---|---|
| K | King | B | Bishop |
| Q | Queen | N | Knight |
| R | Rook | P | Pawn |

## Architecture

The project is organized in layers:

```
src/
├── boardgame/     # generic board game: Board, Piece, Position
├── chess/         # chess rules: ChessMatch, ChessPiece
│   └── pieces/    # King, Queen, Rook, Bishop, Knight, Pawn
└── application/   # terminal interface: Program, UI
```

![Class diagram](docs/chess-system-design.png)

## Concepts applied

Encapsulation, inheritance, polymorphism, abstract classes and methods, enums, custom exceptions, defensive programming, matrices, lists and streams.

## Known limitations

- Castling is allowed even when the king passes through an attacked square
- When promoting to a piece other than the Queen, check and checkmate are not recalculated
- An en passant capture that would save the king is not considered in checkmate detection
- Draws (such as stalemate) are not detected

## Credits

Built during the *Object-Oriented Programming with Java* course by Prof. Dr. Nelio Alves ([DevSuperior](https://devsuperior.com.br/)). The class diagram comes from the course's [system design repository](https://github.com/acenelio/chess-system-design).
