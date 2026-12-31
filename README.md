# spark-parallel-ml

Two machine learning algorithms parallelized with Spark RDDs in PySpark: logistic regression and K-Means. University project for the course Massively Parallel Machine Learning, Universidad Politécnica de Madrid, 2026.

## Projects

| Project | Algorithm | Dataset | Headline result |
|---|---|---|---|
| [p1-logistic-regression](p1-logistic-regression/) | Logistic regression, gradient descent with L2 regularization | Botnet traffic, 1,000,000 rows, 11 features | Accuracy 0.929 in 10-fold cross-validation; maximum speed-up 2.21 with 8 workers, relative to 1 worker |
| [p2-kmeans](p2-kmeans/) | K-Means | Augmented MNIST, 500,000 images of 784 pixels | 8.7 s with 10 workers: 8.5 times faster than the serial version, 4.16 times faster than the parallel version with 1 worker |

The two projects ran on different machines, so their times and speed-ups must not be compared with each other.

Each folder contains a README, the report, the executed notebooks and the figures.

## Environment

Spark 3.5.5 in local mode, Python 3.10 and Jupyter, inside the course Docker container.

## Datasets

The datasets are not included: they were provided by the course and are too large for GitHub. The README of each project says where to put the files.

## Authors

Bilal Soussane and Jin Fa Zheng.
