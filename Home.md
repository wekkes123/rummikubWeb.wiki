Rummikub Game Project
Overview

This repository contains the code for a digital Rummikub game built using JavaScript, React, and a Python backend. The game is designed to detect early signs of dementia through gameplay data, which is recorded and analyzed. Players can interact with the game by placing tiles on the board and using strategic moves, with the goal of enhancing cognitive health monitoring.
Features

    Game Logic: Implements core Rummikub rules and tile management.
    CPU Component API: Monitors game performance using CPU component data.
    Tile Management: Sorts tiles by color or value, and handles auto-expansion of the board when needed.
    Snap to Container: Tiles follow the mouse and snap to the nearest container on drop.
    Audio Feedback: Provides sound cues for tile placement actions.
    Score Calculation: Tracks and displays player scores based on tile placement.

Technologies Used

    Frontend: JavaScript, React, Ant Design, HTML5, CSS
    Backend: Python (for processing game data and user metrics)
    Database: MongoDB (for storing player data and game logs)
    Game Engine: Custom game logic for tile sorting, placement, and game flow.

Getting Started

To get started with the project locally:

    Clone the repository:

git clone https://github.com/yourusername/rummikub-game.git

Install dependencies:

cd rummikub
npm install

Run the project:

    npm start

    For backend setup, navigate to the Python directory and follow the setup instructions in the README there.
