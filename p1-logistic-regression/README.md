# P1: Parallel logistic regression

Logistic regression classifier written in PySpark with the RDD API. It separates botnet traffic from normal traffic, and the experiments measure how the execution time depends on the number of workers, the number of partitions and the use of `cache()`.

Full report: [report.pdf](report.pdf)

## Contents

| Path | Content |
|---|---|
| [notebooks/P1_1_parallel.ipynb](notebooks/P1_1_parallel.ipynb) | Parallel implementation and test run |
| [notebooks/P1_2_crossval.ipynb](notebooks/P1_2_crossval.ipynb) | 10-fold cross-validation |
| [notebooks/P1_3_experiments.ipynb](notebooks/P1_3_experiments.ipynb) | Experiments 1 to 5 |
| [results/times_C.csv](results/times_C.csv) | Time of every run of experiments 2 to 5 |
| [results/exp1_costs_C.csv](results/exp1_costs_C.csv) | Cost per iteration in experiment 1 |
| [figures/](figures/) | Plots of the experiments |

## Dataset

1,000,000 rows with 11 numerical features and a binary label (botnet or normal traffic). The classes are balanced: 500,000 / 500,000. A 400,000-row version is used only in experiment 2.

## Implementation

- Gradient descent with L2 regularization.
- The core functions use only `textFile`, `map`, `reduce` and `count`.
- Mean and standard deviation come from one pass over the data.
- Only sums and counts reach the driver.
- 10-fold cross-validation with persisted random blocks.

## Setup

- Machine: Intel Core i5-1135G7, 4 physical cores / 8 threads, about 8 GB RAM, Docker on WSL2.
- Software: Spark 3.5.5 in local mode, course Docker container.
- Experiments 2 to 5: 10 iterations, learning rate 1.5, lambda 0. Each time is the median of 3 alternated repetitions and covers the whole computation, excluding Spark start-up.

## Findings

### Model

- The cost goes from 0.693 to 0.219 in 10 iterations, with learning rate 1.5 and lambda 0.
- Training accuracy is 0.929. The 10-fold average accuracy is 0.929, with folds between 0.928 and 0.930.

| Learning rate | 0.01 | 0.1 | 0.5 | 1.5 | 5 |
|---|---|---|---|---|---|
| Final cost | 0.668 | 0.513 | 0.308 | 0.219 | 0.172 |

- There is no oscillation up to a learning rate of 5.
- Regularization does not improve training accuracy on this dataset. Lambda 10 makes the cost oscillate.

### Workers

Workers = partitions, 1M rows, no cache:

| Workers | 1 | 2 | 4 | 6 | 8 | 11 |
|---|---|---|---|---|---|---|
| Time (s) | 98.1 | 63.4 | 50.8 | 46.6 | 44.4 | 46.3 |

The maximum speed-up is 2.21 with 8 workers, relative to 1 worker.

![Experiment 2: execution time and speed-up against the number of workers, 1M and 400K rows](figures/exp2_C.png)

### Caching

6 workers, 6 partitions:

| Strategy | Time (s) |
|---|---|
| no cache | 46.5 |
| after `readFile` | 49.5 |
| after `repartition` | 45.8 |
| after `normalize` | 42.6 |
| after `repartition` and `normalize` | 42.5 |

One `cache()` after `normalize` saves about 8%; a second one adds almost nothing. The gain is moderate because Spark reuses the shuffle files of `repartition`, so the CSV is parsed once even without cache.

![Experiment 3b: execution time of each caching strategy](figures/exp3b_C.png)

### Partitions

4 workers, no cache:

| Partitions | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Time (s) | 92.3 | 61.9 | 54.1 | 50.3 | 58.8 | 55.1 | 53.6 | 52.2 |

The time jumps at 5 partitions, because the fifth task runs in a second round. Parallelism is limited by min(workers, partitions).

![Experiment 4: execution time for 1 to 8 partitions with 4 workers](figures/exp4_C.png)

## How to run

1. Put `botnet_tot_syn_l.csv` and `botnet_reduced_l.csv` in `p1-logistic-regression/data/`. The datasets are not included in this repository.
2. Notebooks 1 and 2 read `../data/`, so they need no changes.
3. In notebook 3, set `DATA_DIR` and `OUT_DIR` in the setup cell. The CSV files and the plots are written to `OUT_DIR`.
