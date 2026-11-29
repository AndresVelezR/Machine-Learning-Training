# Machine Learning Training

Core data science and machine learning concepts **implemented from scratch** across 11 Jupyter notebooks — from pandas and data
visualization up to a LeNet-5 CNN in PyTorch and a DPLL SAT solver.

Every notebook follows the same approach: first implement the algorithm by hand with NumPy (convolution, sigmoid, max-pooling,
softmax, gradient descent…), then compare it against the reference library (scikit-learn, OpenCV, PyTorch) in both results and runtime.

## Contents

| # | Notebook | What it covers | Tools |
|---|---|---|---|
| 02 | [Data visualization](notebooks/02-data-visualization/02-data-visualization.ipynb) | EDA of medical insurance costs: histograms, density and violin plots, box plots and grouped bar charts by smoker status, region and sex. | pandas, matplotlib, seaborn |
| 03 | [Python review](notebooks/03-python-review/03-python-review.ipynb) | List comprehensions, dictionaries, file I/O and frequency counting on housing data. | Python, pandas |
| 04 | [NumPy & linear regression](notebooks/04-numpy-linear-regression/04-numpy-linear-regression.ipynb) | Matrix operations with NumPy and linear regression with fitted line and residual visualization. | NumPy, scikit-learn |
| 05 | [Data wrangling](notebooks/05-data-wrangling-pandas/05-data-wrangling-pandas.ipynb) | Filtering, derived metrics, aggregations, sorting and missing values (Goodreads books and daily COVID-19 data). | pandas |
| 06 | [Logistic regression from scratch](notebooks/06-logistic-regression-from-scratch/06-logistic-regression-from-scratch.ipynb) | Sigmoid, gradient updates and decision boundary implemented by hand; compared against scikit-learn's `LogisticRegression`. | NumPy, scikit-learn |
| 07 | [Image filtering & convolution](notebooks/07-image-filtering-convolution/07-image-filtering-convolution.ipynb) | Loop-based convolution: mean, sharpening and gradient filters; Sobel edge detection. | NumPy, OpenCV |
| 08 | [Harris corners & feature classification](notebooks/08-harris-corners-feature-classification/08-harris-corners-feature-classification.ipynb) | Harris corner detector, vectorized convolution (loop vs. NumPy runtime) and image classification with hand-crafted feature maps. | OpenCV, NumPy |
| 09 | [CNN layers from scratch](notebooks/09-cnn-layers-from-scratch/09-cnn-layers-from-scratch.ipynb) | Convolution, ReLU, max-pooling, linear and softmax layers by hand, validated against `torch.nn` and benchmarked. | NumPy, PyTorch |
| 10 | [LeNet-5 on MNIST](notebooks/10-lenet5-mnist-pytorch/10-lenet5-mnist-pytorch.ipynb) | LeNet-5 built layer by layer and trained for 10 epochs: **98.26% test accuracy** (10,000 images). | PyTorch, torchvision |
| 11 | [Propositional logic & SAT](notebooks/11-propositional-logic-sat/11-propositional-logic-sat.ipynb) | Formulas and satisfiability with SymPy, recursion (Fibonacci and its cost) and depth-first search. | SymPy |
| 12 | [DPLL SAT solver](notebooks/12-dpll-sat-solver/12-dpll-sat-solver.ipynb) | DIMACS CNF parsing, unit propagation, pure literal elimination and the full DPLL algorithm; compared against the Glucose solver. | Python, Glucose |

## Getting started

```bash
git clone https://github.com/AndresVelezR/Machine-Learning-Training.git
cd Machine-Learning-Training
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

- Small datasets live next to each notebook. MNIST/EMNIST are downloaded automatically on first run (notebooks 02, 08 and 10).
- Notebook 12 ships the Glucose 4.2.1 source (`glucose-4.2.1.zip`) and builds it with `make` from inside the notebook.
  The benchmark formulas (`randcnf/`) are not included: drop your own `.cnf` files into that folder to run the comparison.

## Highlights

- Understanding what happens **inside** the models, not just calling them: every building block is coded and checked against a reference implementation.
- Measuring: runtime comparisons loop → NumPy → PyTorch, and DPLL vs. an industrial SAT solver.
- End-to-end data workflow: loading, cleaning, EDA, modeling and visualization.

---

Author: **Andrés Vélez Rendón** · [GitHub](https://github.com/AndresVelezR)
