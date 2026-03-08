# Formula 1 Tire Degradation Analysis MATLAB

Overview:

This project is an interactive program that analyzes tire degradation in Formula 1 races using historical lap-time data. The program allows users to select specific seasons, races, and drivers from a large dataset and perform data-driven analysis of tire performance throughout a race.

The system applies numerical analysis techniques to model lap-time behavior throughout a tire's lifespan, enabling exploration of degradation trends and performance patterns.

Dataset:

The program uses historical Formula datasets (1950-2024) obtained from Kaggle. These datasets include:
- Laptimes
- Race metadata
- Driver Information
- Race results
- Pit stop data
The datasets are loaded and processed within MATLAB to allow interactive race analysis.
Kaggle Dataset Link: https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020

Features:

- Interactive selection of year, race, and driver.
- Automated or manual stint comparison.
- Tire compound assignment based on typical F1 strategies.
- Lap-time outlier detection and cleaning.
- Visualization of Lap time performance across stints.
- Tire degradation modeling using numerical methods.

Numerical Analysis Methods:

The program performs several numerical analysis techniques, including:
- Polynomial regression (linear, quadratic, cubic).
- Cubic spline interpolation.
- Residual analysis.
- Root Mean Square Error (RMSE) evaluation.
- R² goodness-of-fit analysis.
- Convergence Analysis for polynomial models.
- Tire degradation rate estimation using numerical differentiation.

Output:

The program produces:
- Cleaned race datasets for selected drivers.
- Visualizations of Lap time performance.
- Tire degradation models for each stint.
- Comparative error analysis of numerical methods.
These outputs allow exploration of how tire performance evolves during a race.

Purpose:

This project demonstrates the application of numerical methods, data analysis, and computational modeling to motorsport performance analysis. It highlights how mathematical techniques can be used to analyze real-world engineering and strategy problems in Formula 1 racing.


