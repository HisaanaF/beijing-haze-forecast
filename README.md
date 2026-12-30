This project was completed for the Data Engineering course at Ajman University 

**Team members:**
- Hisaana Fathima
- Haleema Hafi
- Shaza Fathima
- Seren Tareq

# Forecasting Haze in Beijing

Predicts whether there will be haze (PM2.5 > 150 µg/m³) 6 hours ahead, using air quality and weather data. Data Engineering course project by a team of 4.

## Pipeline
Loading, column standardisation, imputation, merging on timestamp, exploratory analysis, feature engineering, SMOTE (training data only) and classification. The split is time-based: earlier data for training, later data for testing.

## Results (haze class unless stated)
| Model | Recall | Precision | F1 | Macro F1 |
|---|---|---|---|---|
| Baseline (no change) | 0.67 | 0.69 | 0.68 | 0.82 |
| Logistic Regression | 0.88 | 0.50 | 0.64 | 0.78 |
| Random Forest | 0.77 | 0.67 | 0.72 | 0.83 |

**Limitation:** the test period covers only the last few months of 2014.

## Data
The two dataset files are included in this repository. Both are by Song Chen, from the UCI Machine Learning Repository, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):
Files in this repository:
- [Changping air quality data](PRSA_Data_Changping_20130301-20170228.xlsx)
- [Beijing PM2.5 data, 2010–2014](PRSA_data_2010.1.1-2014.12.31.csv)

## How to run
1. `pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn scipy openpyxl`
2. Open the notebook in Google Colab or Jupyter.
3. In Colab, upload both data files. In Jupyter, remove `/content/` from the two file paths.
