# OR gate with a Rosenblatt perceptron

A single perceptron, written in plain Python with no libraries, that learns the logical OR function.

## How it works

The perceptron adds up its weighted inputs and applies a step function:

```
z = w0 + w1·x1 + w2·x2
output = 1 if z >= 0, otherwise 0
```

After each example, the weights move in the direction that reduces the error:

```
error = label - output
w0 = w0 + eta · error
w1 = w1 + eta · error · x1
w2 = w2 + eta · error · x2
```

## Setup

| Parameter | Value |
|---|---|
| Initial bias `w0` | 0 |
| Initial weight `w1` | 0 |
| Initial weight `w2` | 1 |
| Learning rate `eta` | 0.01 |
| Epochs | 10 |

## Result

The perceptron makes its last mistake in epoch 2 and classifies all four inputs correctly from epoch 3 onwards.

Final weights: `w0 = -0.01`, `w1 = 0.01`, `w2 = 1.0`

| x1 | x2 | Output | Expected |
|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 |

OR is linearly separable, which is why a single perceptron can learn it. XOR is not, and would need more than one layer.

## Run it

```bash
git clone https://github.com/Priyansu0/OR_Rosenblatt-perceptron.git
cd OR_Rosenblatt-perceptron
pip install notebook
jupyter notebook "ML(4).ipynb"
```
