# Sokoban in Java

A Sokoban puzzle game with a graphical window and a text view.
Built in a group of three in the course *Advanced Object-Oriented Programming* at Halmstad University.

![The first level of the game](Screenshots/game.png)

## How to play

Use the arrow keys to push every box onto a goal. You can push one box at a time. There are three levels. If no box can be moved any more, the level starts again.

The levels are based on existing Sokoban puzzles. The sources are listed in the project report.

## Design

The game follows Model-View-Controller, and the views are updated with the observer pattern.

| Class | Role |
|---|---|
| `Model` | the board, the rules, and checks for win and loss |
| `View` | Swing window and keyboard input |
| `ConsolePrinter` | second view that prints the board as text |
| `Controller` | interface for input, so another type of control can be used |
| `Levels` | level data and change of level |

More about the design and testing is in the [project report](AOOP_Project.pdf).

## Run it

You need a JDK (version 8 or later). Run from this folder, so the game finds the images:

```bash
javac -d out src/*.java
java -cp out Main
```
