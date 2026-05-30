# MLOps Assignment 1 - House Price Prediction

## Repository Overview

This project implements a machine learning workflow for predicting house prices using the Boston Housing dataset.

Two regression models are implemented:

    1. DecisionTreeRegressor
    2. KernelRidge

The project also demonstrates:

* Git branching workflow
* Reusable machine learning pipeline
* GitHub Actions based Continuous Integration (CI)

---

## Branch Structure

### main

Contains the merged implementation and project documentation.

### dtree

Contains the implementation of the DecisionTreeRegressor model.

### kernelridge

Contains the implementation of the KernelRidge model and GitHub Actions workflow.

---

## Project Files

```
├── README.md
├── requirements.txt
├── misc.py
├── train.py
├── train2.py
└── .github/
    └── workflows/
        └── mlops.yml
```

### File Description

* `misc.py` : Generic utility functions for data loading, preprocessing, training and evaluation.
* `train.py` : Trains and evaluates the DecisionTreeRegressor model.
* `train2.py` : Trains and evaluates the KernelRidge model.
* `requirements.txt` : Project dependencies.
* `mlops.yml` : GitHub Actions workflow file.

---

## Environment Setup

### Create Conda Environment

```
conda create -n mlops python=3.11
```

### Activate Environment

```
conda activate mlops
```

### Install Dependencies

```
pip install -r requirements.txt
```

---

## Running the Models

### Decision Tree Regressor

```
python train.py
```

Expected output:

```
DecisionTreeRegressor MSE: <value>
```

### Kernel Ridge Regressor

```
python train2.py
```

Expected output:

```
KernelRidge MSE: <value>
```

---

## GitHub Actions

A CI workflow is configured in the `kernelridge` branch.

On every push to the `kernelridge` branch:

    1. Repository is checked out.
    2. Python environment is created.
    3. Dependencies are installed.
    4. `train.py` is executed.
    5. `train2.py` is executed.

This ensures both models run successfully whenever new changes are pushed.

---

## Dataset

This assignment uses the Boston Housing dataset, which is loaded manually as per the instructions provided.

Target Variable:

* MEDV (Median Value of Owner-Occupied Homes)
---

## Author

Sourabh Tyagi (G25AI1045)