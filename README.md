# A* Pathfinding Engine

## Overview
This project implements the A* (A-star) pathfinding algorithm to solve the 8-puzzle problem by finding the shortest and most efficient path to the goal state.

## Objective
To optimize pathfinding using heuristic-based search and cost evaluation for efficient problem solving.

## Problem Statement
The 8-puzzle problem consists of a 3x3 grid with numbered tiles and one empty space. The goal is to arrange the tiles in the correct order using the minimum number of moves.

## Algorithm Used
A* Search Algorithm

Formula:
f(n) = g(n) + h(n)

Where:
- g(n) = actual cost from start node
- h(n) = heuristic estimate (Manhattan Distance)

## Features
- Shortest path calculation
- Heuristic-based optimization
- State expansion tracking
- Efficient node exploration
- Goal state reconstruction

## Implementation Details
- Developed using Python
- Implemented in Google Colab
- Used `heapq` for priority queue optimization
- Manhattan Distance heuristic for faster pathfinding

## Project Files
- `a_star_pathfinding.ipynb` → Main implementation notebook
- `a_star_solution_output.png` → Final output and solution path

## Skills Demonstrated
- Algorithms
- Data Structures
- Problem Solving
- Search Optimization
- Heuristic Functions
- Python Programming

## Applications
- Robotics
- Navigation Systems
- Game Development
- Artificial Intelligence
- Route Optimization

## Outcome
Successfully solved the 8-puzzle problem using A* search with optimized pathfinding and efficient state exploration.
