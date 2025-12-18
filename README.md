## Task 1: Problem Formulation & ML Perspective

### **1. Machine Learning Problem Type**
This is a **sequence labeling problem** (Named Entity Recognition - NER). Each token in the text must be classified into predefined categories: B-PER, I-PER, B-ORG, I-ORG, B-LOC, I-LOC, B-EVT, I-EVT, B-PRO, I-PRO, or O (non-entity).

### **2. Supervised Learning Formulation**
- **Input**: Tokenized text with contextual features
- **Output**: Entity label for each token
- **Training**: Annotated token-label pairs from documents
- **Objective**: Learn mapping from token features to entity types

### **3. Classical ML Methods for NER**
Three methods were implemented:
1. **Logistic Regression**: Linear classifier with TF-IDF features
2. **Random Forest**: Ensemble of decision trees
3. **SVM (Support Vector Machine)**: Linear kernel with margin maximization

**Results showed**: SVM performed best (F1: 0.748), Random Forest severely overfit (gap: 0.245), Logistic Regression had best generalization (gap: 0.071).

### **4. Modern LLM Approach (DeepSeek)**
- **Zero-shot extraction**: No training required
- **Prompt engineering**: Structured JSON output requests
- **Semantic understanding**: Contextual comprehension beyond lexical patterns
- **Result**: Underperformed traditional ML (F1: 0.461 vs 0.748 for SVM)

### **5. Model Assumptions Comparison**
- **Linear Models (Logistic/SVM)**: Assume linear separability in feature space
- **Tree-based (Random Forest)**: Assume hierarchical feature relationships
- **LLM (DeepSeek)**: Assume semantic understanding from pre-training
- **Reality**: Linear assumption reasonable for this data (SVM best performer)

### **6. Evaluation Metrics and Justification**
**Primary Metrics Used**:
- **F1-score (weighted)**: Best single metric (balanced precision/recall)
- **Accuracy**: Basic correctness measure
- **Precision**: Correctness of extracted entities (0.726 for SVM)
- **Recall**: Completeness of entity extraction (0.792 for all models)
- **Generalization Gap**: Train-test difference indicating overfitting

**Why These Metrics**:
- **F1-score**: Crucial for imbalanced NER data (majority O labels)
- **Precision**: Important for entity extraction quality
- **Recall**: Critical for finding all relevant entities
- **Generalization analysis**: Essential with small dataset
