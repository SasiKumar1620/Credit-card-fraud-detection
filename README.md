# Credit Card Fraud Detection

## Project Overview
This project detects potentially fraudulent credit card transactions using Machine Learning. It uses a **Logistic Regression** classifier trained on the Kaggle Credit Card Fraud Detection dataset.

The notebook covers data loading, exploratory data analysis, preprocessing, model training, prediction, and evaluation.

## Objectives
- Identify fraudulent and genuine credit card transactions.
- Explore the class distribution and check for missing values.
- Train a Logistic Regression model.
- Evaluate the model using accuracy, precision, recall, F1-score, and a confusion matrix.

## Dataset
- **Dataset:** Credit Card Fraud Detection
- **Source:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Rows:** 284,807 transactions
- **Columns:** 31 (30 input features and 1 target column)
- **Target column:** `Class`
  - `0` = Genuine transaction
  - `1` = Fraudulent transaction
- **Class distribution:** 284,315 genuine transactions and 492 fraudulent transactions.
- **Missing values:** 0

Download the dataset from Kaggle and add it to your Kaggle Notebook, or update the CSV path in the notebook to match your local setup.

## Technologies and Libraries
- Python
- Jupyter Notebook / Kaggle Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Import the required Python libraries.
2. Load the credit card transaction dataset.
3. Inspect the dataset and check missing values.
4. Visualize the genuine-versus-fraud transaction distribution.
5. Separate the input features (`X`) and target (`y`).
6. Split the data into training and testing sets (80:20), using stratification.
7. Scale the features using `StandardScaler`.
8. Train a Logistic Regression model.
9. Predict transaction classes on the test set.
10. Evaluate the model using classification metrics and a confusion matrix.

## Model and Results
**Algorithm:** Logistic Regression (`max_iter=1000`)

Results recorded in the notebook:

| Metric | Result |
|---|---:|
| Test accuracy | 99.914% |
| Fraud precision | 0.83 |
| Fraud recall | 0.63 |
| Fraud F1-score | 0.72 |

**Confusion matrix** (actual classes as rows; predicted classes as columns):

| | Predicted Genuine | Predicted Fraud |
|---|---:|---:|
| Actual Genuine | 56,851 | 13 |
| Actual Fraud | 36 | 62 |

> Note: The dataset is highly imbalanced: fraudulent transactions are much rarer than genuine transactions. Therefore, accuracy alone is not enough to judge the model. Fraud recall and precision are important when evaluating fraud detection performance. These results are from this notebook run and may vary if the data split or model settings change.

## How to Run
### On Kaggle
1. Open the notebook in Kaggle.
2. Add the **Credit Card Fraud Detection** dataset to the notebook.
3. Run the notebook cells from top to bottom.

### Locally
1. Clone or download this repository.
2. Install the required libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Download `creditcard.csv` from the Kaggle dataset and place it in a folder accessible to the notebook.
4. Update the `pd.read_csv(...)` path in the notebook to the location of `creditcard.csv`.
5. Start Jupyter:
   ```bash
   jupyter notebook
   ```
6. Open `credit-card-fraud-detection.ipynb` and run all cells.

## Repository Structure
```text
Credit-Card-Fraud-Detection/
├── README.md
└── credit-card-fraud-detection.ipynb
```

## Future Improvements
- Try class-imbalance techniques such as class weights or resampling, using training data only.
- Compare Logistic Regression with other suitable classification algorithms.
- Tune the decision threshold and evaluate precision-recall trade-offs.
- Use cross-validation and additional evaluation metrics.

## Disclaimer
This is an educational machine-learning project. Its predictions should not be used as the sole basis for real financial decisions.

## Author
Add your name and GitHub profile here.
