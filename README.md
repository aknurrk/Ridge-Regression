# Kernel ridge regression

I fitted a straight line and a curve to the same noisy data. The line misses the dips near the ends of the plot. The Gaussian kernel lets nearby points have more influence on the fit.

![Linear fit and Gaussian kernel ridge regression on 40 simulated observations](figure.svg)

I recreated this example using the notebook’s formula with a fixed noise seed of 42, a bandwidth of 0.5 and a penalty of 0.1. The notebook draws fresh noise, so the points can change between runs.

The notebook also compares polynomial and Gaussian kernels on income data. That section reads a tab-separated file called `KRR_example.csv`.

[Open the notebook](Ridge%20Regression.ipynb) · Python, NumPy, pandas and Matplotlib
