# Weighted Metrics on Test Data 



| Tokenizer | Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|---|
| Atomwise | Random forest | 0.89  | 0.86 | 0.89 |  0.87 |
| 4-mer| TD - IDF + RF | 0.87 | 0.83 | 0.87 |  0.85 |
| 4-mer | TD - IDF + cosine sim + SCV | 0.65 | 0.83 | 0.65 | 0.72 |
| SPE | TD - IDF + RF | 0.85 | 0.83 | 0.85 | 0.84 |
| SPE |  TD - IDF + cosine sim + SCV | 0.62 | 0.84 | 0.62 | 0.70 |

---
# Weighted Metrics on Test Data (GNN)
Test Balanced Accuracy: 0.58
Test Precision (Weighted): 0.84
Test Recall (Weighted): 0.72
Test F1-score (Weighted): 0.77

Test ROC-AUC: 0.5881