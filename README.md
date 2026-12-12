# 🧩 AI Sudoku Solver

An interactive **Sudoku Solver** desktop application in **Python** powered by a **Heuristic algorithm** with step-by-step visual solving, live performance metrics, and image-based puzzle extraction via **OpenCV** and **Tesseract OCR**, built for **Artificial Intelligence (CSC 1304)** at **Shaqra University**.

## ✨ Features
- **Heuristic Solving & Step-by-Step Animation:** Finds empty cells, checks valid candidates (`1–9`) across rows, columns, and `3x3` boxes, prioritizes the cell with the fewest options, and animates steps visually.
- **Playback & Speed Controls:** Adjust speed (`Slow`, `Medium`, `Fast`) and use **Solve**, **Pause / Resume**, and **Reset**.
- **Live Metrics:** Displays **Steps**, **Execution Time**, and **Steps Per Second** while solving.
- **Flexible Input:** Load a sample puzzle, enter/clear numbers (`1–9`, `Backspace`/`Delete`) directly on the grid, or upload a Sudoku image (`PNG`, `JPG`, `JPEG`).

## 📁 Project Structure
```text
ai-sudoku-solver/
├── README.md
├── requirements.txt
├── docs/
│   └── AI_Sudoku_Solver_Presentation.pdf
└── src/
    └── sudoku_solver.py
