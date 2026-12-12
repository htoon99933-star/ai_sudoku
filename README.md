# 🌸🧩 AI Sudoku Solver — CSC 1304

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-ff69b4?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Algorithm-Heuristic%20(MRV)-f48fb1?style=for-the-badge&color=ff85a2" alt="Heuristic">
  <img src="https://img.shields.io/badge/Vision-OpenCV%20%2B%20OCR-fce4ec?style=for-the-badge&labelColor=ff69b4&color=ffe4ec" alt="OpenCV & OCR">
  <img src="https://img.shields.io/badge/Course-CSC%201304%20%7C%20Shaqra%20Univ-d81b60?style=for-the-badge" alt="Course">
</p>

> [!IMPORTANT]
> **🌸 About This Project**
> An interactive **Sudoku Solver** desktop application in **Python** powered by a **Heuristic algorithm** with step-by-step visual solving, live performance metrics, and image-based puzzle extraction via **OpenCV** and **Tesseract OCR**, built for **Artificial Intelligence (CSC 1304)** at **Shaqra University**.

---

## ✨ Features

> [!TIP]
> **🌷 Interactive & Visual Highlights**
> - **Heuristic Solving & Step-by-Step Animation:** Finds empty cells, checks valid candidates (`1–9`) across rows, columns, and `3x3` boxes, prioritizes the cell with the fewest options, and animates steps visually.
> - **Playback & Speed Controls:** Adjust speed (`Slow`, `Medium`, `Fast`) and use **Solve**, **Pause / Resume**, and **Reset**.
> - **Live Metrics:** Displays **Steps**, **Execution Time**, and **Steps Per Second** while solving.
> - **Flexible Input:** Load a sample puzzle, enter/clear numbers (`1–9`, `Backspace`/`Delete`) directly on the grid, or upload a Sudoku image (`PNG`, `JPG`, `JPEG`).

---

## 📁 Project Structure

> [!NOTE]
> **🩷 Repository Layout**
> ```text
> ai_sudoku/
> ├── README.md
> ├── docs/
> │   ├── GAMEPLAY_AND_SOLVING.md
> │   ├── RESULTS_EVALUATION.md
> │   ├── WORKFLOW.md
> │   └── screenshots/
> │       ├── 01_initial_board.png.png
> │       ├── 02_solving_and_solved.png.png
> │       ├── 03_results_evaluation.png.png
> │       ├── 04_workflow_part1_input.png.png
> │       └── 05_workflow_part2_solving.png.png
> └── src/
>     └── sudoku_solver.py
> ```

---

## 🚀 How to Run

> [!WARNING]
> **🎀 Setup & Execution Steps**
> 1. Install **Tesseract OCR** on Windows (default path in code: `C:\Program Files\Tesseract-OCR\tesseract.exe`).
> 2. Install required Python libraries (`customtkinter`, `opencv-python`, `numpy`, `pytesseract`).
> 3. Run the app:
>    ```bash
>    python src/sudoku_solver.py
>    ```

---

## 📸 Documentation, Workflow & Evaluation

| Section | Description | Link |
| :--- | :--- | :--- |
| **🌷 Gameplay & Step-by-Step Solving** | Initial board and live solving snapshots | [`docs/GAMEPLAY_AND_SOLVING.md`](docs/GAMEPLAY_AND_SOLVING.md) |
| **🌸 Workflow & Execution Flow** | Two-stage input, OCR, and heuristic solving workflow | [`docs/WORKFLOW.md`](docs/WORKFLOW.md) |
| **🌺 Results & Evaluation** | Difficulty benchmarks, OCR accuracy, and evaluation chart | [`docs/RESULTS_EVALUATION.md`](docs/RESULTS_EVALUATION.md) |

![Results and Evaluation](docs/screenshots/03_results_evaluation.png.png)

---

## 🎓 Course Information

| Field | Details |
| :--- | :--- |
| **Course** | Artificial Intelligence (CSC 1304) |
| **University** | Shaqra University — College of Computing and Information Technology |
| **Instructor** | Amirah Al-Mutairi |
| **Date** | May 15, 2026 |
| **Team Members** | Danah Abdullah (`446500072`), Htoon alangry (`446500357`), Jwan bjad (`446480431`), Salma atipa (`446500745`) |
