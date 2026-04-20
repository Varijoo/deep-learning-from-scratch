# Deep Learning from Scratch

Building neural network components from the ground up using only NumPy — no Keras, no PyTorch shortcuts. This series of notebooks follows the mathematical derivation of each component before implementing it in code, giving an intuition-first understanding of how deep learning actually works.

## Why from Scratch?
Most deep learning courses jump straight to `model.fit()`. This project takes the opposite approach: implement every piece from scratch so the mechanics are fully understood before using any framework.

## Notebook Series

### 1. `coding_a_single_neuron.ipynb` — The Building Block
- What is a neuron? Weighted sum + bias + activation
- Method 1: Explicit weights and biases per neuron
- Method 2: Vectorised implementation using NumPy dot products
- Batch processing — computing outputs for multiple samples at once

### 2. `coding_one_hidden_layer.ipynb` — Adding Depth
- Extending the single neuron to a full hidden layer
- Matrix shapes and broadcasting rules
- Forward pass through a two-layer network

### 3. `gradient_descent.ipynb` + `gradient_descent_exercises.ipynb` — Learning
- The loss function and why we minimise it
- Partial derivatives and the chain rule
- Manual gradient descent implementation
- Visualising the loss landscape

### 4. `shapes_transpose_broadcasting.ipynb` — NumPy Mechanics
- Matrix transpose operations critical for backprop
- Broadcasting rules that make vectorised code work
- Shape debugging — a practical guide

## Tech Stack
`Python` · `NumPy` · `matplotlib`

## Files
| File | Description |
|------|-------------|
| `coding_a_single_neuron.ipynb` | Neuron fundamentals |
| `coding_one_hidden_layer(2).ipynb` | Hidden layer implementation |
| `gradient_descent_lecture.ipynb` | Gradient descent theory + code |
| `gradient_descent_exercises.ipynb` | Practice problems |
| `shapes_transpose_broadcasting_code(2).ipynb` | NumPy mechanics |

## How to Run
```bash
pip install numpy matplotlib jupyter
jupyter notebook
```
> Start with `coding_a_single_neuron.ipynb` and follow the series in order.
