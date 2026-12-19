# Telco Customer Churn Prediction

A customer churn analysis and prediction project built with Orange Data Mining. The project compares Decision Tree, Random Forest, and Logistic Regression, then explores customer attributes associated with churn.

## Project Files

- `archive/WA_Fn-UseC_-Telco-Customer-Churn.csv` — source dataset (7,043 customer records).
- `archive/churn_predictions.tab` — exported predictions, probabilities, and cross-validation fold information.
- `customer-churn-prediction.ows` — Orange workflow. Keep the `archive/` folder beside it so its saved relative data paths work.
- `models/decision_tree.pkcls`, `models/random_forest.pkcls`, `models/logistic_regression.pkcls` — trained Orange model files, fitted on all 7,043 labeled records after evaluation.
- `screenshots/` — evaluation, ranking, and mosaic screenshots.
- `diagrams/workflow-block-diagram.png` — screenshot of the Orange workflow canvas.

The `.ows` workflow stores widget settings and connections, while the trained `.pkcls` files are separate model artifacts. To reuse a saved model in Orange, load it with **Load Model** and connect it to **Predictions**. Orange models require compatible input attributes.

### Saved Model Artifacts

The `.pkcls` models were fitted on all 7,043 labeled records after the evaluation. They use the learner settings saved in the workflow:

- Decision Tree: binary splits, maximum depth 100, minimum 5 rows to split, minimum 2 rows per leaf, and 95% majority stopping threshold.
- Random Forest: 10 trees and minimum 5 rows to split. The random seed was not fixed.
- Logistic Regression: L2 regularization with `C = 1`.

These full-data models are for reuse with compatible data. The cross-validation scores below come from fold-specific models, not from these saved artifacts.

## Workflow Diagram

![Orange workflow block diagram](diagrams/workflow-block-diagram.png)

## Dataset and Models

The target variable is `Churn`, with classes `Yes` and `No`. `customerID` is treated as an identifier, not a model feature.

- Decision Tree
- Random Forest
- Logistic Regression

## Evaluation Results

The following scores are for the churn class (`Churn = Yes`). `CA` means classification accuracy. The first evaluation used stratified 5-fold cross-validation. The second used 10 random-sampling repetitions with 66% training data per split; stratification was off.

### Stratified 5-fold cross-validation

| Model | AUC | CA | F1 | Precision | Recall | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Decision Tree | 0.609 | 0.747 | 0.487 | 0.526 | 0.454 | 0.322 |
| Random Forest | 0.815 | 0.790 | 0.558 | 0.633 | 0.500 | 0.428 |
| Logistic Regression | **0.845** | **0.805** | **0.600** | **0.657** | **0.553** | **0.476** |

![Cross-validation scores for the churn class](screenshots/cross-validation-scores.png)

Logistic Regression confusion matrix:

| Actual / Predicted | No | Yes |
|---|---:|---:|
| No | 4,635 | 539 |
| Yes | 836 | 1,033 |

![Cross-validation confusion matrix](screenshots/cross-validation-confusion-matrix.png)

### Repeated random sampling

| Model | AUC | CA | F1 | Precision | Recall | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Decision Tree | 0.626 | 0.750 | 0.499 | 0.533 | 0.470 | 0.335 |
| Random Forest | 0.813 | 0.785 | 0.552 | 0.618 | 0.498 | 0.417 |
| Logistic Regression | **0.849** | **0.806** | **0.605** | **0.660** | **0.558** | **0.481** |

![Repeated random-sampling scores for the churn class](screenshots/random-sampling-scores.png)

Logistic Regression confusion matrix pooled over the 10 test rounds:

| Actual / Predicted | No | Yes |
|---|---:|---:|
| No | 15,768 | 1,824 |
| Yes | 2,813 | 3,545 |

![Repeated random-sampling confusion matrix](screenshots/random-sampling-confusion-matrix.png)

The 23,950 random-sampling predictions are repeated test predictions, not 23,950 unique customers. Logistic Regression ranked highest in both evaluations. Its churn recall was about 55%, so it missed about 45% of churn cases in these evaluations.

The `.pkcls` models are fitted to all labeled rows for reuse. They are separate from the fold-specific models used during cross-validation and should not be used to reproduce the cross-validation scores.

## Feature Insights

Orange's Rank widget placed these among the top five features by Gain Ratio and Gini Decrease:

1. Contract
2. OnlineSecurity
3. TechSupport
4. InternetService
5. Tenure

![Ranked churn features](screenshots/feature-ranking.png)

The Mosaic plots show higher churn proportions for some customer groups, including month-to-month contract customers and customers without TechSupport or OnlineSecurity. For example, the TechSupport `Yes` group had 310 churners among 2,044 customers (15.2%) in the displayed data. These are associations in this dataset and do not show that a feature causes churn.

![TechSupport and churn mosaic](screenshots/tech-support-mosaic.png)

## Reproducing the Analysis

1. Install Orange Data Mining.
2. Download or clone this repository.
3. Open `customer-churn-prediction.ows` in Orange. Keep the `archive/` folder next to the workflow; if Orange asks for the data file, select `archive/WA_Fn-UseC_-Telco-Customer-Churn.csv`.
4. Open **Test and Score** to review the model evaluations.
5. Use **Load Model** and **Predictions** to apply an exported `.pkcls` model to compatible data.

## Tools

- Orange Data Mining
- Test and Score
- Rank
- Mosaic Display
- Confusion Matrix
- Save Model and Load Model
