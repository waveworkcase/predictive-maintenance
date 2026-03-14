# Vibration Waveform Forecasting with Linear Regression

## Overview
This project analyzes vibration waveform data from rotating machinery and builds a linear regression model for short-horizon amplitude forecasting. It also converts acceleration signals to velocity RMS (mm/s) for condition assessment based on ISO 10816-3 thresholds.

The workflow is implemented in a Jupyter Notebook and processes all `.txt` files under the `dataset/` directory.

## Objectives
- Parse raw vibration text files into structured time-series data.
- Create lag-based features for supervised learning.
- Train and evaluate a linear regression model per file.
- Save trained models and forecast plots.
- Convert acceleration to velocity RMS and classify machine condition by ISO 10816-3 zones.
- Visualize ISO classification results across files and months.

## Repository Structure
- `notebook2_linear_model copy.ipynb`: Main notebook for full data pipeline, model training, evaluation, and ISO classification.
- `dataset/`: Input vibration waveform files (`.txt`).
- `saved_models/`: Output directory for trained model files (`.pkl`).
- `saved_plots/`: Output directory for generated figures (`.png`).

Note: `saved_models/` and `saved_plots/` are created automatically when running the notebook.

## Requirements
Recommended environment:
- Python 3.9 or newer
- Jupyter Notebook or JupyterLab

Python packages used in the notebook:
- numpy
- pandas
- matplotlib
- scikit-learn
- joblib

## Installation
1. Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

2. Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
```

Windows (PowerShell):

```bash
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn joblib jupyter
```

## How to Run
1. Start Jupyter:

```bash
jupyter notebook
```

2. Open `notebook2_linear_model copy.ipynb`.
3. Run all cells from top to bottom.

The notebook will:
- Read all `.txt` files from `dataset/`
- Train one linear regression model per file
- Report RMSE and MAE
- Save model files to `saved_models/`
- Save prediction and ISO plots to `saved_plots/`

## Method Summary
### 1) Data Parsing
- The parser reads each text file after the separator line.
- Numeric values are mapped to two columns:
  - `Time_ms`
  - `Amplitude`

### 2) Feature Engineering
- Lag features `Lag_1` to `Lag_10` are created from `Amplitude`.
- Rows with missing lag values are dropped.

### 3) Model Training and Evaluation
- Train/test split: 80/20 (time-order preserving).
- Model: `LinearRegression` from scikit-learn.
- Metrics:
  - RMSE
  - MAE

### 4) ISO 10816-3 Conversion and Classification
- Convert acceleration from `G` to `mm/s^2` using:
  - `a_mm_s2 = amplitude_G * 9810`
- Integrate acceleration over time to obtain velocity.
- Remove DC offset from velocity.
- Compute velocity RMS and classify by thresholds:
  - Zone A: RMS < 2.3 mm/s
  - Zone B: 2.3 to < 4.5 mm/s
  - Zone C: 4.5 to < 7.1 mm/s
  - Zone D: >= 7.1 mm/s

## Output Files
Typical outputs generated after execution:
- `saved_models/<input_file_name>.pkl`
- `saved_plots/<input_file_name>.png`
- `saved_plots/iso_zone_classification.png`
- `saved_plots/iso_grouped_by_machine.png`

## Notes and Assumptions
- Input files are expected to contain parseable numeric pairs after a separator line (`---------`).
- The project currently supports month labels found in file names such as `Jun`, `Sep`, and `Oct`.
- Model training is performed independently per file.

## Recommended Git Workflow
```bash
git add .
git commit -m "Add vibration forecasting notebook and documentation"
git push origin <branch-name>
```

## License
Add your preferred license in a `LICENSE` file (for example, MIT) before public distribution.

## Contact
For project maintenance, define an owner or team contact in this section.
