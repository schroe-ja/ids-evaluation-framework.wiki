# Evaluation Overview
CICIDS17 [1] is splittet on 70% training and 30% testing for DNN, DT, and TB. Kitsune is trained on 70% benign data, test on 30% benign and 100% attack data. DNN and DT are evaluated on KDD Cup 99 [2]. 

[1] [https://www.unb.ca/cic/datasets/ids-2017.html](https://www.unb.ca/cic/datasets/ids-2017.html) <br>
[2] [https://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html](https://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html)

## Test Environment 
- CPU: Apple M2 Max - 12 Cores (8E + 4P)
- RAM: 32GB LPDDR5
- OS: MacOS 26.2

# Replication Results 
## CICIDS17

| Model   | Metric     | Source Paper | Framework Result | Difference (%) |
|---------|------------|--------------|------------------:|---------------:|
| TB      | Accuracy   | 0.9986       | 0.999             | +0.04 %        |
|         | $F1$-Score | 0.9980       | 0.997             | -0.10 %        |
| DNN     | Accuracy   | 0.9800       | 0.984             | +0.41 %        |
|         | $F1$-Score | 0.9899       | 0.960             | -3.02 %        |
| Kitsune | Accuracy   | 0.5540       | 0.668             | +20.58 %       |
|         | $F1$-Score | 0.0216       | 0.577             | +2571.296 %    |
| DT      | Accuracy   | -            | 0.999             | -              |
|         | $F1$-Score | -            | 0.997             | -              |

## KDDCUP 99

| Model | Metric   | Source Paper | Framework Result | Difference (%) |
|-------|----------|-------------------:|------------------:|---------------:|
| DNN   | Accuracy | 0.930              | 0.999             | +7.42 %        |
| DNN   | $F1$-Score | 0.955              | 0.999             | +4.61 %        |
| DT    | Accuracy | 0.928              | 0.999             | +7.65 %        |
| DT    | $F1$-Score | 0.953              | 0.999             | +4.87 %        |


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

| Model   | Test Runtime (s) | Time per data sample (ms) | Throughput (samples/s) |
|---------|------------------:|---------------------------:|-----------------------:|
| TB      | 1.832             | 0.00216                    | 463080                 |
| DNN     | 12.799            | 0.01509                    | 66283                  |
| Kitsune | 515.805           | 0.41666                    | 2400                   |
| DT      | 0.344             | 0.000405                   | 2466171                |

![alt](https://github.com/user-attachments/assets/cf9a64e4-0100-4fdd-a7ab-55604b37603f)
<img width="752" height="739" alt="Screenshot From 2026-04-24 11-24-45" src="https://github.com/user-attachments/assets/db01a3a1-2896-4c52-a8ee-363ad53d4834" />

## Resource Efficiency and Sustainability

<img width="1510" height="775" alt="Screenshot From 2026-04-24 11-26-35" src="https://github.com/user-attachments/assets/d354a2d2-0117-49b7-951f-4cda764820ef" />
<img width="621" height="613" alt="Screenshot From 2026-04-24 11-27-18" src="https://github.com/user-attachments/assets/8dc4567e-55be-43be-912e-aeb1b9948c84" />
<img width="1255" height="642" alt="Screenshot From 2026-04-24 11-27-38" src="https://github.com/user-attachments/assets/4b70500f-d05d-4208-86ed-8ac7398d1a51" />

## Cross-Dataset-Evaluation
Next to CICIDS17, the following 3 datasets were used for cross-dataset evaluation:
- CIC-IoT-2023 (IoT-23)
- CIC-IoT-DIAD-2024 (DIAD-24)
- DataSense-CIC-IIoT-2025 (DS-25)

| Features               | Features        |
|------------------------|-----------------|
| Min Packet Length      | ACK Flag Count  |
| Max Packet Length      | FIN Flag Count  |
| Packet Length Mean     | PSH Flag Count  |
| Packet Length Std      | RST Flag Count  |
| Flow IAT Mean          | SYN Flag Count  |

### Result Heatmaps
<img width="1244" height="1132" alt="Screenshot From 2026-04-24 11-30-54" src="https://github.com/user-attachments/assets/48250ae8-5d53-4384-b2b2-7ff6dbc0c577" />
<img width="1244" height="1132" alt="Screenshot From 2026-04-24 11-31-12" src="https://github.com/user-attachments/assets/7bedd2ce-8bb9-43af-b227-c51ae4600575" />

## Adversarial-Robustness-Evaluation
### CICIDS17 Dataset
<img width="1589" height="849" alt="Screenshot From 2026-04-24 11-32-00" src="https://github.com/user-attachments/assets/308b2230-8605-4de3-89b9-b50c68b2897a" />
### DS-25 Dataset
<img width="1331" height="713" alt="Screenshot From 2026-04-24 11-33-10" src="https://github.com/user-attachments/assets/632e7c5f-2331-48fb-81d8-2c55e8842b74" />

