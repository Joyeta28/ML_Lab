# Methodology

## Project
Short-term PM2.5 prediction using CEEMDAN decomposition and a CNN-BiGRU model.

## Research reference
Wu, X., Zhu, J., & Wen, Q. (2024). *Short-term prediction of PM2.5 concentration by hybrid neural network based on sequence decomposition*. PLOS ONE, 19(5), e0299603.
https://doi.org/10.1371/journal.pone.0299603

## Implemented workflow
1. Load and preprocess the hourly PM2.5 dataset.
2. Explore numerical variables using Pearson correlation.
3. Decompose the PM2.5 time series using CEEMDAN.
4. Prepare 24-hour input sequences.
5. Train a CNN-BiGRU model for each decomposed component.
6. Sum component predictions to reconstruct PM2.5 predictions.
7. Evaluate the reconstructed predictions using MAE, RMSE, and R².

## Important implementation difference
MIC feature selection is omitted because the `minepy` dependency could not be installed in the working environment. The notebook therefore uses the candidate explanatory variables without the paper's MIC selection stage. This is a modified reconstruction, not an exact reproduction of the published model.

## Current recorded evaluation
The uploaded notebook contains the following recorded test metrics:
- MAE: 34.022182
- RMSE: 46.22522
- R²: 0.796786
- Test observations: 2,282

These values describe the current notebook run and should not be presented as the paper's published results.

## Output files
- `results/figures/`: plots extracted from the executed notebook.
- `results/pm25_test_predictions.csv`: header template only. Run the notebook's final export cell to generate the actual prediction rows.
- `results/pm25_reconstruction_metrics.csv`: evaluation metrics from the recorded notebook output.
