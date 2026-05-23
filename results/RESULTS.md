# Results

---

## IEEE 5-Bus Transmission System

### Fault Type Classification

#### Baseline Models

**Random Forest**

![RF Confusion Matrix](fault_type_baseline_ieee5bus_rf_confusion_matrix.png)

**XGBoost**

![XGB Confusion Matrix](fault_type_baseline_ieee5bus_xgb_confusion_matrix.png)

---

#### Feature Engineering

![Feature Engineering Confusion Matrix](fault_type_ieee5bus_feature_engineering_confusion_matrix.png)

---

#### SMOTE

![SMOTE Confusion Matrix](fault_type_ieee5bus_smote_confusion_matrix.png)

---

#### SMOTE-Tomek

![SMOTE-Tomek Confusion Matrix](fault_type_ieee5bus_smotetomek_confusion_matrix.png)

---

#### SMOTE-ENN

![SMOTE-ENN Confusion Matrix](fault_type_ieee5bus_smoteenn_confusion_matrix.png)

---

#### Hyperparameter Tuning

![Hyperparameter Tuning](fault_type_ieee5bus_hyperparametertuning.png)

---

#### Class Distribution — Before vs After Balancing (PCA)

**SMOTE**

![SMOTE PCA Plot](fault_type_ieee5bus_smote_pcaplot.png)

**SMOTE-Tomek**

![SMOTE-Tomek PCA Plot](fault_type_ieee5bus_smotetomek_pcaplot.png)

**SMOTE-ENN**

![SMOTE-ENN PCA Plot](fault_type_ieee5bus_smoteenn_pcaplot.png)

---

#### Summary

| Model | Accuracy |
|---|---|
| Random Forest (baseline) | ~88% |
| XGBoost (baseline) | ~91% |
| XGBoost + Feature Engineering | ~95% |
| XGBoost + SMOTE-ENN + Tuning | ~97% |

---

### Fault Location Classification

**Random Forest**

![Location RF Confusion Matrix](fault_location_ieee5bus_rf_confusion_matrix.png)

**XGBoost**

![Location XGB Confusion Matrix](fault_location_ieee5bus_xgb_confusion_matrix.png)

---

## IEEE 33-Bus Distribution System

### Fault Type Classification

#### Baseline — Random Forest

![33-Bus RF Confusion Matrix](fault_type_ieee33bus_rf_confusion_matrix.png)

#### Baseline — XGBoost

![33-Bus XGB Confusion Matrix](fault_type_ieee33bus_confusion_matrix.png)

#### Feature Engineering

![33-Bus Feature Engineering Confusion Matrix](fault_type_ieee33bus_feature_engineering_confusion_matrix.png)

#### Hyperparameter Tuning

![33-Bus Hyperparameter Tuning](fault_type_ieee33bus_hyperparameter_training.png)

#### XGB Grid Diagram

![33-Bus Grid Diagram](ieee33bus_grid_diagram_xgb_confusion_matrix.png)

---

#### Summary

| Model | Accuracy |
|---|---|
| Random Forest (baseline) | 90.9% |
| XGBoost (baseline) | 93.5% |
| XGBoost + Feature Engineering | 97.2% |
| XGBoost + Hyperparameter Tuning | 97.1% |
