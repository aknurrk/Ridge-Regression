# Kernel ridge regression

I fitted a straight line and a curve to the same noisy data. The line misses the dips near the ends of the plot. The Gaussian kernel lets nearby points have more influence on the fit.

![Linear fit and Gaussian kernel ridge regression on 40 simulated observations](figure.svg)

I recreated this example using the notebook’s formula with a fixed noise seed of 42, a bandwidth of 0.5 and a penalty of 0.1. The notebook draws fresh noise, so the points can change between runs.

The notebook also compares polynomial and Gaussian kernels on income data. That section reads a tab-separated file called `KRR_example.csv`.

[Open the notebook](Ridge%20Regression.ipynb) · Python, NumPy, pandas and Matplotlib

## Why this approach?

A line gives a baseline. The Gaussian kernel lets the curve bend locally, and the penalty controls how closely the curve tracks noise. Keeping the simulated points fixed within a run makes the penalty comparison easier to interpret.

## Run the notebook

Use Python 3.12 in a fresh virtual environment.

```sh
git clone https://github.com/aknurrk/Ridge-Regression.git
cd Ridge-Regression
python -m pip install jupyterlab numpy matplotlib pandas
python -m jupyterlab "Ridge Regression.ipynb"
```

Run the first six code cells for the simulation. To repeat the noise exactly, set `np.random.seed(42)` after the NumPy import and before the first draw. The separate income exercise needs `KRR_example.csv`, which is absent from this repository. Stop before `pd.read_csv` unless you have that file.
