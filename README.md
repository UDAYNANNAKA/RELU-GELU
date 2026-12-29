# ReLU & GELU Activation Functions

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UDAYNANNAKA/RELU-GELU/blob/main/RELU%26GELU.ipynb)

A Python notebook implementing and visualizing **ReLU (Rectified Linear Unit)** and **GELU (Gaussian Error Linear Unit)** activation functions from scratch using NumPy and Matplotlib.

---

## Overview & Implementation

1. **ReLU (`np.maximum(0, x)`)** — Implemented from scratch and plotted across `[-5, 5]` (100 points) and `[-10, 10]` (1,000 points), showing the piecewise-linear zero-threshold behavior.
2. **GELU (`0.5 * x * (1 + tanh(sqrt(2/pi) * (x + 0.044715 * x^3)))`)** — Implemented using the standard `tanh` approximation and plotted across `[-5, 5]` (100 points), illustrating its smooth, non-linear transition around zero.

---

## Tech Stack

- **Language:** Python 3
- **Numerical Computing:** `numpy`
- **Visualization:** `matplotlib`
- **Environment:** Google Colab / Jupyter Notebook

---

## Getting Started

### Option 1: Run in Google Colab
Click the **Open in Colab** badge above and run the cells in order.

### Option 2: Run Locally
```bash
git clone https://github.com/UDAYNANNAKA/RELU-GELU.git
cd RELU-GELU
pip install numpy matplotlib jupyter
jupyter notebook "RELU&GELU.ipynb"
```

---

## Project Structure

```text
RELU-GELU/
├── RELU&GELU.ipynb   # ReLU and GELU implementations & plots
└── README.md         # Project documentation
```
