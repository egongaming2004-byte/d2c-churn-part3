# Part 3: Churn Prediction Framework & Model Infrastructure

This repository hosts the complete machine learning pipeline, serialized model files, and performance validation reports for Part 3 of the Customer Churn project.

## Project Structure
* `churn_model.ipynb`: End-to-end data processing, feature scaling, model training, and evaluation notebook.
* `model.pkl`: Serialized production pipeline artifact containing the trained Random Forest classifier.
* `metrics.json`: Standardized JSON log containing model performance details.
* `error_analysis.md`: False positive and false negative profile register with specific customer case reviews.
* `model_card.md`: High-level documentation detailing the model's architecture, scope, and operational metrics.
* `requirements.txt`: Python package requirements.

## How to Execute the Training Pipeline

1. Ensure the underlying raw datasets (`rfm_modeling_snapshot.csv`) are placed directly within this repository's root path directory.
2. Install the tracking dependencies via the terminal:
```bash
   pip install -r requirements.txt