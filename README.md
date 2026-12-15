# jogo-da-velha

Tic-tac-toe ("jogo da velha" in Portuguese) against a bot that picks its moves with minimax and alpha-beta pruning. Made for an Artificial Intelligence course at UNIFOR.

![A game in progress](docs/preview.png)

## How the bot plays

- The board is kept as a 3x3 array.
- On its turn, the bot tries every empty cell and scores the outcome with minimax: +1 if X wins, -1 if O wins, 0 for a tie. It plays the cell with the best score for its side.
- Alpha-beta pruning skips branches that can't change that choice.
- Who plays X and who plays O is drawn at random each round.

## Running

Plain HTML, CSS and JavaScript, served by a small Express server:

```bash
npm install
node server.js
```

Then open http://localhost:3000.
