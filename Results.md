# Replication Results

# Standardized Evaluation
## Extended Metrics of CICIDS17 Dataset

| Model | Precision | Recall | Accuracy | $F1$-Score | Roc-Auc | MCC |
| ----- | --------- | ------ | -------- | -------- | ------- | --- |
| TB    | 0.997     | 0.996  | 0.999    | 0.997    | 0.999 | 0.996 |
| DNN   | 0.936     | 0.985  | 0.984    | 0.960    | 0.999 | 0.950 |
| Kitsune | 0.674   | 0.505  | 0.668    | 0.577    | 0.753 | 0.322 |
| DT    | 0.997     | 0.996  | 0.999    | 0.997    | 0.998 | 0.996 |

## Operational Relevance
- False Positive Per Volume (FPPV) measures False Positives relative to the volume of analyzed data.

| Model | $C_{ID}$ | FPPV (FP per GB) |
| ----- | --------- | ------ |
| TB    | 0.980 | 1081 |
| DNN   | 0.862 | 22481 |
| Kitsune | 0.076 | 188657 |
| DT    | 0.980 | 1081 |