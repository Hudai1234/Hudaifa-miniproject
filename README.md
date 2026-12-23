# Computational Hydro-Ecological Quality Prognostication Using Ensemble Learning Architecture

## Project Overview
WaterGuard classifies water samples into **Low, Moderate or High** pollution from ten routine measurements. It compares a Decision Tree with a Random Forest, then extends the work to several monitoring stations that share trained models instead of raw readings, with Zero Trust checks against faulty or tampered stations.

## Objectives
- Predict the pollution level of water samples.
- Compare Random Forest with Decision Tree, Logistic Regression, SVM and XGBoost.
- Let monitoring stations collaborate without a central server or raw-data sharing.
- Balance each station's classes with a statistical (Gaussian) synthetic data generator.
- Reject untrustworthy station models using Zero Trust verification.
- Evaluate under clean and poisoned conditions.

## Technologies Used
- Python
- Google Colab
- scikit-learn
- XGBoost
- SciPy
- NumPy
- Pandas
- Matplotlib
- Joblib

## Dataset
The results below use a **synthetic stand-in** of 2,500 records (2,000 training, 500 test). It is not field or official data.

Inputs: pH, dissolved oxygen, BOD, COD, total dissolved solids, conductivity, turbidity, nitrate, temperature, chloride.

## Methodology
1. **Preprocessing:** 80/20 stratified split; median imputation from training data.
2. **Core models:** majority class, Logistic Regression, Decision Tree (depth 10), Random Forest (100 trees).
3. **Stations:** 6 peers with non-IID data.
4. **Synthetic data:** per-class Gaussian generator at each station.
5. **Decentralized learning:** one exchange of trees between neighbouring stations.
6. **Zero Trust:** accept a neighbour's model only if it is accurate enough on the station's own validation data.
7. **Evaluation:** accuracy, precision, recall, F1, kappa, confusion matrices, feature importance.

## System Configuration
| Parameter | Value |
|---|---|
| Stations | 6 |
| Trees per station | 30 |
| Topology | Ring with two extra links |
| Malicious station | Station 5 (Low/High labels swapped, 150 trees) |
| Trust margin | 0.15 |
| Random seed | 42 |

## Experimental Results
### Core comparison (%)
| Model | Accuracy | Precision | Recall | F1 | Kappa |
|---|---:|---:|---:|---:|---:|
| Majority class | 34.40 | 11.47 | 33.33 | 17.06 | 0.00 |
| Logistic Regression | 85.60 | 85.51 | 85.63 | 85.51 | 0.78 |
| Decision Tree | 79.80 | 79.90 | 79.86 | 79.88 | 0.70 |
| **Random Forest** | **86.00** | **85.98** | **86.02** | **85.99** | **0.79** |

### Five-algorithm comparison (10 iterations, accuracy %)
| Model | Mean | Std. dev. | Random Forest minus model | p-value |
|---|---:|---:|---:|---:|
| Random Forest | 85.06 | 1.53 | | |
| Decision Tree | 78.12 | 1.99 | +6.94 | <0.001 |
| Logistic Regression | 86.12 | 1.02 | -1.06 | 0.108 |
| SVM | 85.92 | 1.20 | -0.86 | 0.152 |
| XGBoost | 84.60 | 1.19 | +0.46 | 0.514 |

Random Forest was significantly better than the Decision Tree only. Its differences from the other three were not significant (corrected resampled t-test).

### Clean vs poisoned (%)
| Approach | Clean Accuracy | Poisoned Accuracy | Clean F1 | Poisoned F1 | Clean High Recall | Poisoned High Recall |
|---|---:|---:|---:|---:|---:|---:|
| Centralized RF | 86.00 | 85.60 | 85.99 | 85.64 | 89.38 | 88.13 |
| Server ensemble | 85.40 | 71.80 | 85.32 | 72.00 | 94.38 | 64.38 |
| Plain decentralized | 82.70 | 54.08 | 82.40 | 47.00 | 90.73 | 38.75 |
| **Proposed** | **84.77** | **84.72** | **84.77** | **84.63** | **90.73** | **91.50** |

### Other results
- Zero Trust (poisoned): 3 links to the malicious station rejected, 1 honest link wrongly rejected. Clean: 1 honest link rejected.
- Train on synthetic, test on real (generator fitted on the pooled training data): 83.80% accuracy.
- Membership inference AUC, proposed method: 0.527 clean, 0.524 poisoned (centralized RF: 0.692 and 0.722).

## Key Findings
- Random Forest beat the single Decision Tree by 6.2 points, but was only 0.4 points above Logistic Regression.
- Under poisoning, the proposed method kept 84.72% accuracy, against 54.08% for plain decentralized sharing.
- With no attacker, the centralized and server methods were slightly more accurate than the proposed method.

## Project Structure
```text
├── WaterGuard_Pollution_Prediction.ipynb
└── README.md
```

## How to Run
1. Open the notebook in Google Colab.
2. Optionally upload your dataset as `water_quality.csv` (10 feature columns plus `Pollution_Level`).
3. Select *Runtime → Run all*.

## Limitations
- Synthetic data
- Simulated stations
- A single simple attack
- One exchange round
- One train/test split
- No formal privacy guarantee

## Future Enhancements
- Field data from both seasons
- Cross-validation and tuning
- Boosting models
- IoT sensors
- Real-time alerts
- A web or mobile app

## Team
- Chandru V
- T. Hudaifa Mahzumia
- Bharanika A S

**Mentor:** Dr. Malathi K.

Saveetha Engineering College
