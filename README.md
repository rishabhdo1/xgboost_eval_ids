# XGBoost Performance Analysis on IDS Datasets

## Overview
This project evaluates the performance of XGBoost on multiple Network Intrusion Detection datasets:
- NSL-KDD
- UNSW-NB15
- CICIDS2017

It is designed for comparative research, not real-time detection.

## Project Structure

```text
XGBoost_Performance_Analysis/
|
|-- datasets/
|   |-- NSL_KDD/
|   |-- UNSW_NB15/
|   `-- CICIDS2017/
|-- models/
|-- results/
|-- graphs/
|-- reports/
|-- src/
|   |-- data_loader.py
|   |-- preprocessing.py
|   |-- trainer.py
|   |-- evaluator.py
|   |-- visualizer.py
|   |-- compare.py
|   |-- utils.py
|   `-- config.py
|-- main.py
|-- requirements.txt
`-- README.md
```

## Features
- Dataset loading with modular loader functions.
- Automatic dataset summary generation.
- Missing value handling, duplicate removal, categorical encoding.
- XGBoost training and model serialization.
- Full evaluation metrics and attack-wise metrics.
- Automatic graph generation as PNG.
- Cross-dataset comparison CSV and graphs.
- Research summary report generation.

## Dataset Placement
Place raw files inside these folders:
- datasets/NSL_KDD/
- datasets/UNSW_NB15/
- datasets/CICIDS2017/

The loader can combine multiple files per dataset directory.

## Installation
```bash
pip install -r requirements.txt
```

## Run
```bash
python main.py
```

## Key Outputs
### Results
- results/NSL_KDD_metrics.csv
- results/UNSW_metrics.csv
- results/CICIDS_metrics.csv
- results/overall_comparison.csv
- results/*_attack_metrics.csv

### Graphs
- graphs/confusion_matrix.png
- graphs/feature_importance.png
- graphs/f1_attack.png
- graphs/precision_attack.png
- graphs/recall_attack.png
- graphs/dataset_comparison.png
- graphs/training_time_comparison.png
- graphs/prediction_time_comparison.png
- graphs/overall_performance_comparison.png
- graphs/*_class_distribution.png
- graphs/*_confusion_matrix.png
- graphs/*_feature_importance.png

### Reports
- reports/*_summary.json
- reports/research_summary.md

## Notes
- No feature scaling is applied because XGBoost does not require it.
- Target column is inferred from common labels and can be configured in src/config.py.
- Add new datasets by implementing a loader in src/data_loader.py and updating configuration.
