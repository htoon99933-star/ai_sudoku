# 📈 Results & Evaluation — AI Sudoku Solver

This document presents the evaluation slide, charts, and performance summary for the **AI Sudoku Solver** project.

---

## Evaluation Overview & Visual Results

![Results and Evaluation](screenshots/03_results_evaluation.png.png)

---

## Summary of Reported Metrics
- **Solving Time by Difficulty:**
  - **Easy:** `0.7 Seconds`
  - **Medium:** `1.5 Seconds`
  - **Hard:** `2.8 Seconds`
  - **Evil:** `4.2 Seconds`
  - All levels complete within the `< 5s` threshold.
- **Heuristic Intelligence:** Uses the **MRV Heuristic** to reduce unnecessary attempts and backtracking.
- **OCR Precision:** `98%` digit extraction accuracy using **OpenCV** preprocessing.
- **System Stability:** Consistent performance across test cases without runtime errors.
- **Before vs. After:** Shows the transition from the initial empty/unsolved grid (`00:00.00`, `0` steps) to the completed `9x9` solution (`81` steps, `00:18.23`).
