# PM2.5 Prediction Using CEEMDAN and CNN-BiGRU

## Project Overview

This project implements a hybrid deep learning approach for short-term PM2.5 concentration prediction using CEEMDAN decomposition and a CNN-BiGRU model.

The implementation is based on the research paper:

**Wu, X., Zhu, J., & Wen, Q. (2024).** Short-term prediction of PM2.5 concentration by hybrid neural network based on sequence decomposition. *PLOS ONE, 19*(5), e0299603.

[Read the research paper](https://doi.org/10.1371/journal.pone.0299603)

## Methodology

The project follows these main steps:

1. Load and preprocess the hourly PM2.5 dataset.
2. Explore the dataset using statistical analysis and Pearson correlation.
3. Decompose the PM2.5 time series using CEEMDAN.
4. Prepare 24-hour input sequences.
5. Train a CNN-BiGRU model for each decomposed component.
6. Combine component predictions to reconstruct the final PM2.5 prediction.
7. Evaluate the model using MAE, RMSE, and R².

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow / Keras
- EMD-signal (CEEMDAN)

## Repository Structure

- `notebooks/`: Jupyter Notebook containing the implementation.
- `results/figures/`: Generated visualizations.
- `results/`: Prediction results and evaluation metrics.
- `docs/`: Additional methodology documentation.

## Important Note

This is a research-paper reconstruction. The MIC feature-selection step is omitted in this implementation, and all candidate input features are used instead. Therefore, this is a modified reconstruction rather than an exact reproduction of the published method.

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the notebook using Google Colab or Jupyter Notebook.
4. Run the notebook cells in order.

## Evaluation Metrics

The model is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

The results are provided in the `results/` directory.
