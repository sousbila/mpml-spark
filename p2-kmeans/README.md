# P2: Parallel K-Means

K-Means in two versions, a serial one and a parallel one on Spark RDDs. The experiments measure how the parallel version scales with the number of workers, and the effect of computing the distances with vectorised NumPy instead of a loop over the centroids.

Full report: [report.pdf](report.pdf)

## Contents

| Path | Content |
|---|---|
| [notebooks/01_serial_kmeans.ipynb](notebooks/01_serial_kmeans.ipynb) | Serial version |
| [notebooks/02_parallel_kmeans.ipynb](notebooks/02_parallel_kmeans.ipynb) | Parallel version |
| [notebooks/03_experiments.ipynb](notebooks/03_experiments.ipynb) | Scalability and vectorisation experiments |
| [figures/](figures/) | Plots stored in the notebooks |

## Dataset

Augmented MNIST: 500,000 images of 784 pixels. The label is not used.

## Implementation

- Serial version with NumPy and pandas.
- Parallel version with one Spark job per iteration: broadcast centroids, `map`, `reduceByKey`, `mapValues`, `collect`.
- Pixels cached as `uint8`, one partition per core, one reduce partition, vectorised distances.

![Centroids found by the parallel version with K = 10](figures/centroids.png)

## Setup

- Machine: MacBook Air M4, 10 cores (4 performance, 6 efficiency), 16 GB RAM, Docker with 8.7 GiB.
- Software: Spark 3.5.5 in local mode, Python 3.10, course Docker container.
- Scalability: K = 10, 10 iterations, loading included, median of 3 runs.
- Vectorisation: K from 5 to 25, 10 iterations, loading excluded, one run per point.
- In both experiments the machine pauses for 60 s before each number of workers.

## Findings

All the numbers come from `03_experiments.ipynb`. Notebooks 1 and 2 print slightly different times because they ran without the pause.

### Scalability

| Version | Time (s) |
|---|---|
| serial | 73.7 |
| parallel, 1 worker | 36.1 |
| parallel, 4 workers | 11.7 |
| parallel, 10 workers | 8.7 |
| parallel, 13 workers | 9.3 |

- With 10 workers, the parallel version is 8.5 times faster than the serial version and 4.16 times faster than the parallel version with 1 worker. The two ratios have different baselines.
- There is no gain beyond the 10 cores, and the speed-up stays well below the number of workers. Causes discussed in the report: only 4 of the 10 cores are fast, and Spark has a fixed cost per iteration.

![Execution time against the number of workers, with the serial time as reference](figures/scalability_time.png)

![Speed-up relative to the parallel version with 1 worker](figures/scalability_speedup.png)

### Vectorised distances

With 1 worker, the loop over the centroids takes 1.29 times as long as the vectorised distances at K = 5, and 2.23 times as long at K = 25.

![Execution time of the vectorised and loop versions for K from 5 to 25](figures/vectorisation_time.png)

### Reproducibility

With the same seed, the parallel result is identical for every number of workers. The serial and parallel results are not identical: cluster sizes differ by a few points.

## How to run

1. Put `mnist_0.5M.csv` in `p2-kmeans/notebooks/`. The dataset is not included in this repository.
2. Run the notebooks from that folder. The Spark driver memory is set to 8 GB in the notebooks.
