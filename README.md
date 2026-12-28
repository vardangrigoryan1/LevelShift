# LevelShift
Identifying and developing new methods for detecting level shifts in data. Covers anomaly detection, statistical test comparison and handling skewed, non-normal real-world data.

# REVANCHIST Statistical Method
The REVANCHIST statistical method (also called Vardan's 2) applies a systematic sequence of Kruskal-Wallis tests to detect and locate a level shift point in series data.

The method begins at a given starting point and moves from left to right. The data is divided into equal Windows, defined by either the Window size **W** *(the length of each Window)* OR the number of Windows **N** *(which consequently determines the Window size W)*. Starting from the second Window, REVANCHIST sequentially applies the **Kruskal-Wallis test**, a nonparametric rank-based test to the Current Window and all Windows before it, checking whether they come from the same distribution. When the test finds a significant difference, the method stops and reports the start *(OR end)* of the Current Window as the approximate Level Shift point.

<h2 align="center" style="margin: 0;">
  <strong>©Vardan Grigoryan</strong>
</h2>
<!-- Copyright © 2026 Vardan Grigoryan -->
