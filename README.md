# Synthetic Data Generation & Uncertainty-Aware ML Validation

## Project Overview

This project builds and evaluates a structured machine learning framework for generating synthetic datasets from sensitive tabular data and validating their real-world predictive utility.

The objective is to determine whether synthetic data can:

- Preserve statistical and structural properties of real datasets  
- Maintain downstream model performance  
- Provide reliable prediction confidence  
- Support privacy-conscious ML experimentation  

The system combines synthetic data generation, reproducible ML pipelines, statistical validation, and uncertainty analysis into a unified benchmarking workflow.

---

## Business Problem

Organizations handling regulated or sensitive data (finance, healthcare, customer analytics) often face:

- Restricted data sharing  
- Compliance and privacy constraints  
- Limited production data access for experimentation  
- Risk of overfitting on small samples  

Synthetic data offers a scalable solution — but only if its impact on model performance and reliability is measurable.

This project builds that measurement framework.

---

## End-to-End ML Workflow

### 1. Data Preparation

- Loading and preprocessing of multiple structured benchmark datasets  
- Consistent feature handling and encoding  
- Train/test splitting to prevent data leakage  
- Standardised workflow applied across datasets for reproducibility  

---

### 2. Synthetic Data Generation

- Implementation of a synthetic data generation process in Python  
- Creation of synthetic replicas derived from real training data  
- Application of identical preprocessing steps to synthetic datasets  
- Modular experimentation enabling comparison across datasets  

---

### 3. Statistical Comparison

Prior to model evaluation, real and synthetic datasets are compared using:

- Feature-wise statistical summaries  
- Distribution comparisons  
- Correlation structure analysis  

This ensures synthetic data is examined for statistical alignment before being used in predictive tasks.

---

### 4. Downstream Model Evaluation

Synthetic data utility is evaluated using supervised classification tasks:

- Training models on real training data  
- Training equivalent models on synthetic training data  
- Evaluating both on held-out real test data  
- Comparing predictive performance metrics  

This provides a practical assessment of whether synthetic data retains predictive signal.

---

### 5. Uncertainty & Model Behaviour Analysis

Beyond performance metrics, the framework examines:

- Variability in model outputs  
- Differences in predictive behaviour when trained on synthetic vs real data  
- Stability of results across experiments  

This supports evaluation of model reliability when synthetic data is used for training.

---
## Results Snapshot

Across evaluated datasets:

- Models trained on synthetic data demonstrated varying levels of performance relative to models trained on real data  
- Performance differences were observed across datasets  
- Predictive behaviour differed depending on training source (real vs synthetic)  
- Synthetic-only training introduced measurable changes in model outputs  

**Key Observation:** Statistical similarity between datasets does not necessarily result in equivalent predictive performance.

---
## Technical Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Statistical validation techniques  
- Jupyter Notebook  

---


## Practical Applications

This framework can support:

- Privacy-aware ML experimentation  
- Model prototyping in restricted environments  
- Data augmentation strategies  
- Risk-sensitive predictive systems  
- Benchmarking synthetic data solutions  

---

## Future Enhancements

- Integration with differential privacy techniques  
- GAN-based or deep generative approaches  
- Calibration metrics (ECE, Brier score)  
- Automated evaluation dashboards  
- Production API deployment  

---
