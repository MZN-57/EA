# Neuroevolution for Handwritten Digit Recognition

Training a neural network on **MNIST** with evolutionary algorithms instead of gradients, and comparing them with standard backpropagation. The project tests **Differential Evolution (DE)**, a hybrid of **DE and Genetic Algorithms (DE+GA)**, and **Backpropagation (BP)**.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Approach

- **Network:** fully connected network with one hidden layer (128 ReLU units) and a softmax output. The forward pass for the evolutionary methods is implemented in NumPy.
- **Differential Evolution:** each individual in the population is a full set of network weights; fitness is classification accuracy. Several variants were tested: mutation strategy (`rand/1`, `best/1`), population size (50 vs. 100), crossover type (binomial vs. exponential) and scaling factor F.
- **DE + GA:** adds genetic-algorithm operators (tournament selection, mutation, fitness sharing) to DE to keep the population diverse and avoid early convergence.
- **Backpropagation:** the same architecture trained in TensorFlow/Keras as a reference.

## Results

| Method | Best test accuracy | Runtime |
|---|---|---|
| Differential Evolution | 55.6% | ~6.5 min |
| DE + GA (low F, pop. 50, binomial) | 66.7% | ~13 min |
| **Backpropagation** | **97.95%** | – |

**Takeaways:**
- Adding GA operators to DE improved accuracy by about 11 percentage points over the best pure-DE setup.
- Gradient-free optimization struggles with the very large search space of network weights; backpropagation is far more accurate and efficient for this task.
- Evolutionary methods are better suited to smaller search spaces, such as tuning hyperparameters or architectures.

<p align="center">
  <img src="Screenshots/DE+GA.png" alt="DE+GA results" width="600">
</p>

## Repository contents

| File | Description |
|---|---|
| `EA_Project.ipynb` | Data loading, network implementation, DE, DE+GA and BP experiments, plots |
| `Project_Documentation.pdf` | Full project report |
| `Screenshots/` | Result plots |

## How to run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
jupyter notebook EA_Project.ipynb
```

MNIST is downloaded automatically through Keras (`tensorflow.keras.datasets.mnist`).

## Tech stack

Python · NumPy · TensorFlow/Keras · scikit-learn · Pandas · Matplotlib · Streamlit
