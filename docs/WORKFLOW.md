# 🔄 Workflow & Execution Flow — AI Sudoku Solver

This document presents the full application workflow split into two sequential stages, where **Stage 2 (Solving & Visualization)** continues directly from **Stage 1 (Input & Puzzle Extraction)**.

---

## 1. Stage 1: Start, Input Selection & OCR Pipeline
Covers starting the application and preparing the `9x9` board via manual input, picking a random puzzle, or uploading an image processed with **OpenCV** (`Grayscale + Gaussian Blur`, `Adaptive Threshold`, `Find Contours`, `Order 4 corner points`, `Perspective Warp 450×450`, `Split into 81 cells`) and **Tesseract OCR** before passing the grid to the solver.

![Workflow Stage 1: Input and OCR](screenshots/04_workflow_part1_input.png.png)

---

## 2. Stage 2: Board Validation, Heuristic Solving & Output (Depends on Stage 1)
Takes the prepared board from Stage 1, validates it (`Board valid?`), locks given cells, starts the timer and stats, selects the empty cell with the fewest valid candidates (MRV), handles backtracking and pause/resume states, and displays the final board and stats.

![Workflow Stage 2: Solving and Output](screenshots/05_workflow_part2_solving.png.png)
