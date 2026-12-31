<img src="https://raw.githubusercontent.com/JD3M0N/JD3M0N/main/assets/icon-hex.png" width="72" align="right" alt="">

# Hex player

**An AI that plays Hex with Monte Carlo Tree Search.**

Artificial Intelligence course, University of Havana, 2025.

[Hex](https://en.wikipedia.org/wiki/Hex_(board_game)) is a board game where each player tries to connect two opposite sides. It cannot end in a draw.

## How the player thinks

For each move it repeats four steps until its time runs out (2 seconds by default):

1. **Selection:** walk down the tree, balancing good moves and unexplored ones (UCT).
2. **Expansion:** add a new move.
3. **Simulation:** play the rest of the game at random.
4. **Backpropagation:** send the result back up the tree.

## Getting started

Python 3 with Tkinter, with no extra packages:

```bash
python -m src.game
```

The window asks for the board size and who plays each side.

## License

MIT. See [LICENSE](LICENSE).
