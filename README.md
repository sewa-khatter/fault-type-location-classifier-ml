# Fault Type & Location Classifier — ML on Power Distribution Networks

A machine learning project for **automated fault detection and localization** in power distribution systems, built on two benchmark networks: the **IEEE 5-Bus Transmission System** (real dataset) and a **custom-simulated IEEE 33-Bus Distribution System**.

---

## Project Overview

Electrical faults in power grids — if undetected — can cause equipment damage, blackouts, and safety hazards. This project applies supervised machine learning to:

1. **Classify the type of fault** (No Fault, Single Line-to-Ground, Line-to-Line, Double Line-to-Ground, Three-Phase)
2. **Predict the fault location** (which branch/bus in the network)

Two separate pipelines are built — one per network — each with their own preprocessing, feature engineering, and model training stages.

---

## Repository Structure

```
fault-type-location-classifier-ml/
├── data/
│   └── README.md                               ← Dataset instructions
├── notebooks/
│   ├── 01_ieee5bus_preprocessing_model.ipynb   ← 5-Bus: preprocessing + modeling
│   └── 02_ieee33bus_simulation_model.ipynb     ← 33-Bus: simulation + modeling
├── results/
│   ├── confusion_matrix.png
│   └── feature_importance.png
├── README.md
└── requirements.txt
```

---

## Datasets

### IEEE 5-Bus Transmission System (Real Dataset)
- Source: **IEEE Dataport** — publicly available TLFaultDataset benchmark
- **42 features**: three-phase voltage (Va, Vb, Vc) and current (Ia, Ib, Ic) readings across each of the 5 transmission line segments (e.g., `Va12` = Phase-A voltage on line connecting Bus 1 and Bus 2)
- **2 outputs**: fault type (6 classes) and fault location (6 classes)
- Preprocessing: outlier clipping (voltage capped at 400 kV, current at 25 kA), RobustScaler normalization, LabelEncoder for categorical targets

### IEEE 33-Bus Distribution System (Simulated)
- Network topology and branch impedances from the standard IEEE 33-bus benchmark
- Custom simulation pipeline built from scratch using:
  - **Backward-Forward Sweep Load Flow** to compute pre-fault bus voltages and currents
  - **Symmetrical Components Method** (sequence networks) to simulate fault currents for all four fault types
  - Gaussian noise injection to replicate real sensor measurement variability
- **10,000 samples** generated with realistic class imbalance (70% no-fault, mirroring real-world distributions)
- **96 voltage drop features** across all 32 branches (3 phases x 32 branches), plus engineered features
- Fault location encoded as branch ID (e.g., `1213` = branch between Bus 12 and Bus 13)

> Raw data files are not included in this repository due to size. See `data/README.md` for instructions on obtaining or regenerating them.

---

## Notebooks

### `01_ieee5bus_preprocessing_model.ipynb`
Covers the full pipeline for the IEEE 5-Bus dataset:
- Data loading and inspection
- Outlier detection and clipping
- Feature scaling with RobustScaler
- Label encoding for fault type and location
- Baseline models: Random Forest and XGBoost
- Advanced techniques: feature engineering (power features, phase differences, zero-sequence components, statistical aggregates), SMOTE, SMOTE-Tomek, SMOTE-ENN for class imbalance
- Hyperparameter tuning with RandomizedSearchCV
- Feature importance visualization

### `02_ieee33bus_simulation_model.ipynb`
Covers the full simulation and modeling pipeline for the IEEE 33-Bus system:
- Network definition (bus data, branch impedances, load data)
- BFS load flow solver implementation
- Three-phase fault simulation using symmetrical components
- Dataset generation (10,000 samples across 5 fault classes and 32 branch locations)
- EDA: boxplots for fault vs no-fault voltage distributions
- RobustScaler normalization
- Feature engineering: voltage imbalance ratio, phase ratios, deviation from mean, zero-sequence proxy
- Baseline comparison: Random Forest vs XGBoost
- Hyperparameter tuning with RandomizedSearchCV (f1_macro scoring)

---

## Results Summary

### IEEE 5-Bus — Fault Type Classification

| Model | Accuracy |
|---|---|
| Random Forest (baseline) | ~88% |
| XGBoost (baseline) | ~91% |
| XGBoost + Feature Engineering | ~95% |
| XGBoost + SMOTE-Tomek + Tuning | **~97%** |

### IEEE 33-Bus — Fault Type Classification

| Model | Accuracy |
|---|---|
| Random Forest (baseline) | 90.9% |
| XGBoost (baseline) | 93.5% |
| XGBoost + Feature Engineering | 97.2% |
| XGBoost + Tuning | **97.1%** |

> Fault location classification results are included in the respective notebooks.

---

## Fault Types Covered

| Code | Fault Type | Description |
|---|---|---|
| `no_fault` | No Fault | Normal operating condition |
| `1ph_to_g` / `L-G` | Single Line-to-Ground | Most common real-world fault (~80% of faults) |
| `2ph` / `L-L` | Line-to-Line | Phase-to-phase short circuit |
| `2ph_to_g` / `DLG` | Double Line-to-Ground | Two phases shorted to ground |
| `3ph` / `L-L-L` | Three-Phase | Rare but most severe fault |

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/fault-type-location-classifier-ml.git
cd fault-type-location-classifier-ml
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Get the data**

For 5-Bus: Download `TLFaultDataset.csv` (see `data/README.md`) and place it in `data/`.

For 33-Bus: The dataset is generated inside the notebook itself — just run all cells and the simulation will produce the CSV automatically.

**4. Run the notebooks**
```bash
jupyter notebook
```
Open and run the notebooks in order from the `notebooks/` folder.

---

## Tech Stack

| Library | Purpose |
|---|---|
| `pandas`, `numpy` | Data manipulation |
| `scikit-learn` | Preprocessing, Random Forest, model evaluation |
| `xgboost` | Gradient boosted tree classifier |
| `imbalanced-learn` | SMOTE, SMOTE-Tomek, SMOTE-ENN |
| `pandapower` | Power system reference (33-bus topology) |
| `matplotlib`, `seaborn` | Visualization |

---

## Author

**Sewa Khatter** — B.Tech student working on ML applications in power systems.

---

## License

This project is for academic and educational purposes.
