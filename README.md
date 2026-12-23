# Kernel ridge regression

How do you fit a curve without letting every noisy point pull it in a different direction?

I started with ordinary least squares and added a penalty that keeps the coefficients small. Then I tried polynomial and Gaussian kernels. Both let the fitted curve bend, but they do it in different ways. A polynomial kernel sets the degree of the curve, while a Gaussian kernel controls how far each observation’s influence reaches.

## Try it

Open the [notebook](Ridge%20Regression.ipynb) in Jupyter with NumPy, pandas and Matplotlib. The application section reads a tab-separated file named `KRR_example.csv` from the working directory.

Try keeping the kernel fixed and increasing the penalty. Then hold the penalty fixed and change the Gaussian bandwidth. Comparing those plots makes it easier to see what each parameter does.
