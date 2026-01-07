# Retail Demand Forecasting

This project contains the source code and data structure for retail demand forecasting.

## Structure

- `data/`: Contains raw, interim, and processed data.
- `notebooks/`: Jupyter notebooks for exploration and analysis.
- `src/`: Source code for the project (data loading, features, models, pipelines).
- `artifacts/`: Model artifacts, encoders, and metrics.
- `api/`: FastAPI application for serving predictions.
- `dashboard/`: Streamlit dashboard for visualization.
- `scripts/`: Utility scripts for training and inference.
- `tests/`: Unit tests.
- `monitoring/`: Scripts for monitoring data and model drift.
- `ci/`: CI/CD configuration files.

## Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Run training:
   ```bash
   python scripts/train_model.py
   ```
