# Conways-Game-of-Life_Python

A Python implementation of Conway’s Game of Life, a zero-player cellular automaton that simulates the emergence of complex patterns from simple rules.
Overview
The Game of Life was devised by mathematician John Conway in 1970. It demonstrates how complexity can arise from simplicity: each cell on a grid lives, dies, or reproduces based on a few basic rules. Despite the simplicity, the system can evolve into surprisingly intricate and dynamic patterns.
This project visualizes that evolution using Python, offering both an educational example of simulation logic and a visually engaging demonstration of emergent behavior.
Rules of the Game
At each generation, every cell in the grid follows these rules:
Any live cell with fewer than two live neighbors dies (underpopulation).
Any live cell with two or three live neighbors lives on to the next generation (survival).
Any live cell with more than three live neighbors dies (overpopulation).
Any dead cell with exactly three live neighbors becomes a live cell (reproduction).
Features
Customizable grid size and initial states
Step-by-step or continuous simulation
Adjustable speed for visualization
Option to randomize the initial board
Lightweight and dependency-minimal
