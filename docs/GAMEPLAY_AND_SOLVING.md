# 🎮 Gameplay & Step-by-Step Solving — AI Sudoku Solver

This document covers the initial state of the Sudoku application and the live solving process captured during execution.

---

## 1. Initial Board State (Before Solving)
The application starts with a clean `9x9` board, live counters (`Steps: 0`, `Execution Time: 00:00.00`, `Steps Per Second: 0.00`), speed options (`Slow`, `Medium`, `Fast`), and controls to load a puzzle, upload an image, solve, pause, or reset.

![Initial Sudoku Board](screenshots/01_initial_board.png.png)

---

## 2. During Solving & Solved Grid
The heuristic solver scans empty cells, evaluates valid candidates (`1–9`), selects the most constrained cell, and updates the grid step by step with live metrics:

- **In-Progress Snapshot (`Solving...`):** `Steps = 59`, `Execution Time = 00:12.28`, `Steps Per Second = 4.80`.
- **Completed Grid Snapshot:** `Steps = 81`, `Execution Time = 00:18.23`, `Steps Per Second = 4.44`.

![During Solving and Solved Grid](screenshots/02_solving_and_solved.png.png)
