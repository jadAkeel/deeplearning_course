# Deep learning notebooks

Seven course notebooks explore how a neural network learns. Start with a single sigmoid neuron, implement backpropagation for scalar values, then compare a hand-written training loop with PyTorch.

**First run without a dataset** — Open [Backpropagation from scratch](Notebook/dl02.ipynb) for a four-example training loop or [PyTorch basics](Notebook/torch01.ipynb) for tensor operations and automatic differentiation.

## Learning path

| Notebook | What to look for |
| --- | --- |
| [01 · A single neuron](Notebook/dl01.ipynb) | Compare NumPy gradient descent with scikit-learn logistic regression on the same split. |
| [02 · Backpropagation from scratch](Notebook/dl02.ipynb) | Trace how `Value.backward()` visits the graph and accumulates gradients. |
| [03 · Binary classification](Notebook/dl03.ipynb) | Train a multilayer perceptron with log loss and full-batch updates. |
| [04 · Mini-batches](Notebook/dl04.ipynb) | Shuffle examples, update every batch and plot the decision boundary. |
| [05 · Momentum](Notebook/dl05.ipynb) | Compare the weight updates with notebook 04. Follow the velocity stored for each parameter. |
| [PyTorch basics](Notebook/torch01.ipynb) | Practice reshaping tensors, computing gradients and defining an `nn.Module`. |
| [06 · The PyTorch model](Notebook/dl06_pytorch.ipynb) | Train a 2 → 4 → 1 network with binary cross-entropy and SGD with momentum. |

## Setup

From the repository root, use Python 3.12 and create a virtual environment.

```sh
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. Then run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open a notebook inside `Notebook/` and run its cells in order with a fresh kernel.

## Data

Notebooks 01 and 03–06 read `Age_Salary_Buy.csv` from their working directory. The original course data is not included. To try the exercises, copy [sample.csv](Notebook/sample.csv) to `Notebook/Age_Salary_Buy.csv`. This gives you 48 synthetic examples. The local copy is ignored by Git.

To use your own data, provide a header and exactly three numeric columns in this order.

| Age | EstimatedSalary | Buy |
| ---: | ---: | ---: |
| 28 | 42000 | 0 |
| 39 | 53000 | 1 |

Use a binary label of 0 or 1. Notebooks 04–06 divide salary by 1,000 before scaling. The saved plots and metrics come from earlier runs. Expect different results with the sample and random weight initialization.

## Course material

[MIT 6.S191 · Introduction to Deep Learning, lecture 1 (PDF)](Notebook/6S191_MIT_DeepLearning_L1.pdf)
