# Graph Neural Networks for Absolute Breast Cancer Risk Prediction

The proposed framework integrates clinical and genomic information to predict absolute breast cancer risk using Graph Neural Networks (GNNs). The project compares traditional survival models with graph-based learning approaches and provides interpretable risk estimation through an iCARE-inspired framework, with SHAP used for model explainability.
Traditional survival models often struggle to capture complex nonlinear relationships between patients. This project constructs a patient similarity graph and applies Graph Neural Networks to learn from both individual patient features and neighborhood relationships.

---

## Dataset

This project uses the **TCGA-BRCA** dataset obtained from the **Genomic Data Commons (GDC)**.

The dataset is **not included** in this repository due to data usage policies and file size limitations.

See `data/README.md` for details.

---

## Models Evaluated

### Traditional Survival Models

- Cox Proportional Hazards
- Random Survival Forest

### Graph Neural Networks

- Graph Convolutional Network (GCN)
- GraphSAGE
- Graph Attention Network (GAT)

---

## Workflow

<p align="center">
  <img src="https://github.com/user-attachments/assets/39b00845-10b3-45b6-b46e-0f1b9ad95e4a" width="400">
</p>

## Key Outcomes

- Successfully integrated clinical and gene expression data from TCGA-BRCA.
- Constructed a patient similarity graph for graph-based survival learning.
- GCN achieved the best predictive performance among the evaluated GNN models.
- Generated interpretable 5-year and 10-year absolute risk estimates using an iCARE-inspired framework.
- SHAP identified the most influential clinical and genomic features affecting predictions.

## Results

### Model Performance

| Model | Accuracy | ROC-AUC | Precision (Event) | Recall (Event) | F1-score (Event) |
|:------|---------:|---------:|------------------:|---------------:|-----------------:|
| **GCN** | **0.9087** | **0.8538** | **0.62** | **0.69** | **0.65** |
| GraphSAGE | 0.8942 | 0.8103 | 0.58 | 0.54 | 0.56 |
| GAT | 0.8702 | 0.7925 | 0.50 | 0.53 | 0.70 |

The proposed **GCN** model achieved the highest accuracy and ROC-AUC among the evaluated graph neural network architectures.

---

### Absolute Risk Estimation

| Risk Group | 5-Year Risk (%) | 10-Year Risk (%) |
|------------|----------------:|-----------------:|
| Low | 10.63 | 20.09 |
| Medium | 17.08 | 31.21 |
| High | 23.07 | 40.79 |

The predicted survival probabilities were converted into clinically interpretable **5-year** and **10-year** absolute risk estimates using an iCARE-inspired framework.

---
### Kaplan–Meier Survival Analysis

<img width="650" src="https://github.com/user-attachments/assets/11ff2b41-a521-437d-bd11-a819edf7ff4f"  />

The Kaplan–Meier survival curves demonstrate clear separation between the predicted risk groups. The **Low Risk** group maintained the highest survival probability, while the **High Risk** group showed the steepest decline, indicating poorer prognosis. These results suggest that the proposed GCN framework effectively stratifies patients according to survival risk.

---

### SHAP Explainability

<img width="650" src="https://github.com/user-attachments/assets/02f3a779-8112-44a1-918b-dd7203cd4167" />

The SHAP summary plot identifies the most influential clinical and genomic features contributing to the model's predictions. It illustrates both the relative importance of each feature and the impact of high and low feature values on the predicted risk, improving the interpretability of the proposed framework.
