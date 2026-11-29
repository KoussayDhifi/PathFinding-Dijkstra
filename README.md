# PathFinding-Dijkstra

An interactive grid-based pathfinding visualizer built with Python and Pygame. It lets you place a start point, destination, and obstacles, then uses Dijkstra's algorithm to find a shortest path.

## Features

- Interactive 1280×720 grid
- Visualize Dijkstra's algorithm
- Add obstacles to the grid
- Set start and destination points
- Reset the grid
- Display the shortest path in gray

## Requirements

- Python 3
- Pygame

## Installation

1. Clone or download this project.
2. Install Pygame:

```bash
pip install pygame
```

## Running the Application

From the project directory, run:

```bash
python main.py
```

## Controls

| Action | Control |
|---|---|
| Set start point | Left mouse button |
| Set destination point | Right mouse button |
| Add/remove obstacles | Middle mouse button |
| Run Dijkstra's algorithm | Enter |
| Reset the grid | R |
| Close the application | Window close button |

## How It Works

The application divides the window into 32-pixel cells. Dijkstra's algorithm explores reachable cells and records the predecessor of each visited cell. Once the destination is reached, the application reconstructs and displays the path back to the start.

## Grid Colors

- Green: Available cell
- Yellow: Start point
- Blue: Destination point
- Aqua: Obstacle
- Gray: Visited cells and the resulting path
- White: Shortest-path cells
- Red: Mouse hover highlight
