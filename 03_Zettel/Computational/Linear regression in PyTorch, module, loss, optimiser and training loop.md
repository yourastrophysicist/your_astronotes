---
title: "Linear regression in PyTorch, module, loss, optimiser and training loop"
type: zettel
created: 2026-10-13
moc:
  - "[[Computational_Astrophysics_MOC]]"
tags:
  - zettel
  - computational-astrophysics
  - machine-learning
  - pytorch
  - python
---

# Linear regression in PyTorch, module, loss, optimiser and training loop

> *Fitting a line with PyTorch is "shooting a fly with a cannon", and it is done on purpose. The four pieces of the code are the same for any model, however large.*

## The four pieces

| piece | in the notebook | role |
| :--- | :--- | :--- |
| data | `torch.arange`, `torch.randn`, `train_test_split` | tensors, split into training and test set |
| model | a class that inherits from `nn.Module`, with `nn.Linear(1, 1)` and a `forward` method | $y(x, \mathbf{w}) = w_1 x + w_0$ |
| loss | `nn.MSELoss()` | mean of the squared residuals |
| optimiser | `torch.optim.SGD(model.parameters(), lr=...)` | $\mathbf{w} \leftarrow \mathbf{w} - \eta \nabla E$ |

## The code

```python
import torch
from torch import nn
from sklearn.model_selection import train_test_split

x = torch.arange(0, 10, 0.1).view(-1, 1)      # column of shape (100, 1)
y = 2 * x                                     # exact relation
Y = y + 1.2 * torch.randn(x.size())           # Gaussian noise added

x_train, x_test, Y_train, Y_test = train_test_split(x, Y, test_size=0.3)

class LinearRegression(nn.Module):
    def __init__(self):
        super().__init__()
        self.linear = nn.Linear(1, 1)

    def forward(self, x):
        return self.linear(x)

model = LinearRegression()
criterion = nn.MSELoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.01)

losses = []
for epoch in range(100):
    optimizer.zero_grad()
    output = model(x_train)
    loss = criterion(output, Y_train)
    losses.append(loss.item())
    loss.backward()
    optimizer.step()
```

## The loop, line by line

| line | what it does |
| :--- | :--- |
| `optimizer.zero_grad()` | sets the stored gradients to zero, because PyTorch adds new gradients to the old ones |
| `model(x_train)` | calls `forward` and returns the prediction |
| `criterion(output, Y_train)` | computes the loss |
| `loss.backward()` | backpropagation, computes $\partial E / \partial w$ for every weight |
| `optimizer.step()` | updates the weights with the learning rate |

- An **epoch** is one pass over the training set. The stopping criterion here is 100 epochs.
- The run takes less than a second. Afterwards the loss against the epoch and the fitted line are plotted.

## Training and test set

- The model is fitted on one part of the data and judged on a part it never saw. Usually 20% or 30% is kept out, here 30%.
- A loss that is low on the training set and high on the test set means the model memorised the noise (overfitting, my addition).

## What to keep

- Inheriting from `nn.Module` is what gives a user-defined model the PyTorch machinery, such as the list of parameters, automatic differentiation and execution on CPU or GPU.
- `nn.Linear(1, 1)` is a network layer with one input and one output, so one weight and one bias. It is the linear model with one basis function ([[Linear basis function models, linear in the weights and not in the input]]).
- For this problem the answer is known in closed form ([[Maximum likelihood with Gaussian noise gives least squares and the Moore-Penrose pseudo-inverse]]), so the notebook can be checked against it. The fitted slope should be close to 2.
- The whole training set is passed at each step, so although the optimiser is called SGD each step is a full gradient step ([[Gradient descent, stochastic gradient descent and the learning rate as a hyperparameter]]).
- PyTorch and TensorFlow run the same code on CPU and GPU, already parallelised ([[CPU, GPU and TPU as hardware for machine learning]]).

---

## Wikipedia definitions

- **PyTorch**. An open source machine learning library with tensor computation on GPUs and automatic differentiation. ([Wikipedia](https://en.wikipedia.org/wiki/PyTorch))
- **Scikit-learn**. A Python library of machine learning algorithms and utilities such as data splitting. ([Wikipedia](https://en.wikipedia.org/wiki/Scikit-learn))
- **Automatic differentiation**. A set of techniques to evaluate the derivative of a function specified by a program. ([Wikipedia](https://en.wikipedia.org/wiki/Automatic_differentiation))
- **Mean squared error**. The average of the squares of the differences between estimated and true values. ([Wikipedia](https://en.wikipedia.org/wiki/Mean_squared_error))
- **Training, validation and test data sets**. The division of data into a part used to fit a model and parts used to evaluate it. ([Wikipedia](https://en.wikipedia.org/wiki/Training,_validation,_and_test_data_sets))

> Definitions are paraphrased from Wikipedia (CC BY-SA). Follow the links for the full articles.

## Vault Connections

- **Parent MOC**: [[Computational_Astrophysics_MOC]]
- **Source lecture note**: 2026-10-13 Computational Astrophysics, Lecture 04
- **Prof source**: POD_CA26_Lecture2_Machine_Learning.pdf, slide 38
- [[Python Class Architecture for Astronomical Pipelines]]
- [[Deep neural networks and backpropagation for astronomical spectra]]
- [[Using scientific code responsibly - documentation, versions and notebook state]]
- **Verify**. The code is rebuilt from what was read aloud, not copied from the notebook. Check it against "Linear regression in PyTorch" in the course Drive folder, in particular the noise factor 1.2, the learning rate and the variable names. In class `zero_grad` was described as finding the zero of the derivative. It resets the gradients.
