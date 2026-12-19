# Telco Customer Churn Prediction

A customer churn analysis project built with Orange Data Mining. It compares three classification models and explores which customer attributes are associated with churn.

## Dataset

The project uses the Telco Customer Churn dataset, with 7,043 customer records. The target is `Churn`, with the classes `Yes` and `No`.



## Models

- Decision Tree
- Random Forest
- Logistic Regression

## Evaluation

The models were evaluated using two methods:

1. **Stratified 5-fold cross-validation**
2. **Random sampling:** 10 repetitions, with 66% of the data used for training in each repetition. Stratification was off.

The table reports scores for the churn class (`Churn = Yes`). `CA` is classification accuracy.

### Stratified 5-fold cross-validation

| Model | AUC | Accuracy | F1 | Precision | Recall |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 0.609 | 0.747 | 0.487 | 0.526 | 0.454 |
| Random Forest | 0.815 | 0.790 | 0.558 | 0.633 | 0.500 |
| Logistic Regression | **0.845** | **0.805** | **0.600** | **0.657** | **0.553** |

### 10 repeated random samples

| Model | AUC | Accuracy | F1 | Precision | Recall |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 0.626 | 0.750 | 0.499 | 0.533 | 0.470 |
| Random Forest | 0.813 | 0.785 | 0.552 | 0.618 | 0.498 |
| Logistic Regression | **0.849** | **0.806** | **0.605** | **0.660** | **0.558** |

Logistic Regression had the strongest scores in both evaluations. The results are similar across the two methods.

## Confusion Matrices

For Logistic Regression, the cross-validation confusion matrix was:

| Actual / Predicted | No | Yes |
|---|---:|---:|
| No | 4,635 | 539 |
| Yes | 836 | 1,033 |

The random-sampling confusion matrix pools predictions across the 10 test rounds. Its 23,950 predictions are repeated test predictions, not unique customers.

## Feature Insights

Orange's Rank widget identified these among the highest-ranked features:

1. Contract
2. OnlineSecurity
3. TechSupport
4. InternetService
5. Tenure

The Mosaic plots show different churn proportions across customer groups. These are associations in this dataset and do not establish that a feature causes churn.

## Tools

- Orange Data Mining
- Test & Score
- Rank
- Mosaic Display
- Confusion Matrix

## Project Files

```text
data/
  WA_Fn-UseC_-Telco-Customer-Churn.tab

workflow/
  customer churn predictor.ows

models/
  Add exported .pkcls model files here

outputs/
  churn_predictions.tab

screenshots/
  workflow-overview.png
  cross-validation-scores.png
  cross-validation-confusion-matrix.png
  random-sampling-scores.png
  random-sampling-confusion-matrix.png
  feature-ranking.png
  tech-support-mosaic.png

diagrams/
  workflow-block-diagram.png
