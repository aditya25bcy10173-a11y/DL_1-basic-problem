# Deep Learning Basics — Irrigation Need Classifier

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Deep+Learning+Basics&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Deep Learning Basics banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/DL_1-basic-problem"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/DL_1-basic-problem?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/DL_1-basic-problem/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/DL_1-basic-problem?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/DL_1-basic-problem/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/DL_1-basic-problem?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A small TensorFlow/Keras binary-classification notebook that explores predicting whether a plant needs watering from soil moisture, temperature, and sunlight-hour inputs.

<p align="center">
  <img src="https://img.shields.io/badge/Python-ML-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## Notebook overview

The notebook builds a small in-memory dataset with three input features: soil moisture, temperature in Celsius, and sunlight hours. The target column, `needs_water`, is binary. The notebook scales features, uses a stratified train/test split, and defines a compact neural network.

## Workflow

```mermaid
flowchart TD
    A[Create sample tabular dataset] --> B[Select features and target]
    B --> C[Min-max feature scaling]
    C --> D[Stratified train/test split]
    D --> E[Dense neural network]
    E --> F[Train with binary cross-entropy]
    F --> G[Evaluate / experiment]
```

## Model

```text
Input: 3 features
      |
Dense(8, ReLU)
      |
Dense(1, Sigmoid)
      |
Binary prediction: needs_water
```

The notebook imports TensorFlow/Keras, NumPy, pandas, and scikit-learn. It also begins an optimizer experiment using stochastic gradient descent.

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/DL_1-basic-problem.git
cd DL_1-basic-problem
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas scikit-learn tensorflow jupyter
jupyter notebook DL_1.ipynb
```

## Important limitations

- The notebook creates a small illustrative dataset directly in code; it is not a field-collected agricultural dataset.
- The sample size is very small and is not sufficient to establish real-world predictive performance.
- Treat this as a learning exercise in binary classification and neural-network training, not an irrigation recommendation system.

## File

- `DL_1.ipynb` — dataset creation, preprocessing, train/test split, and Keras model experiments.

## License

No license file was identified during this README refresh.