# Mean-Shift Clustering Tutorial

This repository contains a Jupyter notebook demonstrating the Mean-Shift clustering algorithm applied to a mall customer dataset.

## Overview

Mean-Shift is a non-parametric clustering algorithm that automatically determines the number of clusters by finding density peaks in the data. This tutorial shows how to implement it using scikit-learn on customer segmentation data.

## Dataset

The `mall.csv` file contains customer information with the following features:
- CustomerID: Unique customer identifier
- Gender: Customer gender
- Age: Customer age
- Annual Income (k$): Annual income in thousands of dollars
- Spending Score (1-100): Customer spending score

For clustering, we use Annual Income and Spending Score as features.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn

## Installation

Install the required packages using pip:

```bash
pip install pandas numpy matplotlib scikit-learn
```

## Usage

1. Ensure `mall.csv` is in the same directory as the notebook
2. Open `mean_shift.ipynb` in Jupyter Notebook or JupyterLab
3. Run the cells in order

The notebook will:
- Load and explore the data
- Apply Mean-Shift clustering with bandwidth=20
- Visualize the resulting clusters
- Display the number of clusters found

## Key Parameters

- **Bandwidth**: Set to 20 in this example. Controls the kernel size and influences the number of clusters found. Higher values result in fewer clusters.

## Output

The algorithm automatically determines the optimal number of clusters based on the data density. The visualization shows:
- Different colored points for each cluster
- Black dots marking cluster centers

## Related Work

For comparisons with other clustering algorithms (K-Means, DBSCAN, Hierarchical Clustering), check my other GitHub repositories.

## License

This project is for educational purposes.