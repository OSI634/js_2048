# 2048 Game

A browser-based implementation of the classic 2048 puzzle game, where players combine matching numbered tiles to reach the 2048 tile.

## Project Description

This project is a JavaScript implementation of the 2048 game. The game is played on a 4×4 grid where numbered tiles move in four directions. When two tiles with the same value collide, they merge into one tile with their values added together.

The goal is to reach the 2048 tile while earning as many points as possible.

## Live Preview

Try the game online:

[DEMO LINK](https://OSI634.github.io/js_2048/)

## Game Controls

- **Arrow Up** - move tiles upwards.
- **Arrow Down** - move tiles downwards.
- **Arrow Left** - move tiles to the left.
- **Arrow Right** - move tiles to the right.
- **Start** - begin a new game.
- **Restart** - reset the current game and start again.

## Technologies Used

This project was developed using:

- **HTML5** - for the structure of the game interface.
- **SCSS (Sass)** - for styling the game board, tiles, and interface elements.
- **JavaScript (ES6)** - for game logic, keyboard controls, and DOM manipulation.
- **BEM methodology** - for maintaining a consistent CSS naming convention.
- **Git** - for version control and tracking code changes.
- **GitHub** - for repository hosting and deployment.

## Getting Started

### Requirements

To run this project locally, you will need:

- Node.js
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/OSI634/js_2048.git
   ```

2. Navigate to the project directory:

   ```bash
   cd js_2048
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

## Features

- 4×4 interactive game board.
- Tile movement in four directions using keyboard arrows.
- Automatic generation of new tiles after moves.
- Merging tiles with matching values.
- Score tracking during gameplay.
- Win condition when reaching the 2048 tile.
- Lose condition when no more moves are available.
- Start and restart functionality.
- Dynamic updates of the game board and status messages.
