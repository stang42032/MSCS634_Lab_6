# MSCS 634 – Lab 6: Association Rule Mining

**Student:** Shuyang Tang  
**Course:** MSCS 634 – Data Mining

## Purpose

This project applies association rule mining to the UCI Online Retail dataset. The goal is to discover frequent itemsets and meaningful product relationships using the Apriori and FP-Growth algorithms.

## Dataset

The project uses the **Online Retail** dataset from the UCI Machine Learning Repository. The data contains item-level retail transaction records, including invoice numbers, product descriptions, quantities, dates, prices, customers, and countries.

## Methods

The notebook performs the following steps:

1. Loads and cleans the retail transaction data.
2. Removes cancellations, missing records, invalid quantities/prices, and duplicate transaction-item records.
3. Converts the data into a transaction-by-item Boolean matrix.
4. Uses Seaborn to visualize frequently purchased products and item co-occurrence.
5. Mines frequent itemsets using Apriori with a minimum support of 1%.
6. Mines frequent itemsets using FP-Growth with the same support threshold.
7. Compares execution times and verifies that both algorithms identify the same frequent itemsets.
8. Generates association rules using a minimum confidence of 30%.
9. Evaluates rules using support, confidence, and lift.
10. Visualizes association rules using a confidence-vs-lift scatter plot.

## Key Insights

The notebook identifies products that frequently occur together in customer transactions. Rules with lift greater than 1 indicate positive associations and can be useful for cross-selling, recommendation systems, product placement, and promotional bundling.

The exact strongest rules and execution-time comparison are generated from the actual dataset when the notebook is executed. This avoids hard-coding results that could differ across Python, mlxtend, hardware, or dataset versions.

## Apriori vs. FP-Growth

Both algorithms should produce the same frequent itemsets when given identical transaction data and minimum-support thresholds. Their main difference is computational strategy.

Apriori uses candidate generation and repeated database scans, while FP-Growth constructs and mines an FP-tree. FP-Growth generally reduces the candidate-generation overhead and is therefore often faster, particularly when the transaction database contains many possible combinations.

The notebook records the measured execution times so the comparison is based on the actual experiment.

## Challenges and Decisions

### Data cleaning
The original dataset contains cancellations, missing descriptions, and invalid quantity/price records. These records were removed before basket construction.

### Basket transformation
The item-level records were converted into a Boolean transaction-item matrix so that each transaction could be processed by the association-rule algorithms.

### Threshold selection
A minimum support of 1% and minimum confidence of 30% were selected as reasonable starting thresholds. The same support threshold was deliberately used for Apriori and FP-Growth to make the algorithm comparison fair.

### Rule interpretation
Confidence alone can be misleading when a product is already very common. Lift was therefore included to identify associations stronger than expected under independence.

## Files

- `MSCS_634_Lab_6.ipynb` – Complete Jupyter Notebook
- `README.md` – Project documentation
- `data/` – Dataset directory

## How to Run

Install the required Python packages:

```bash
pip install pandas numpy matplotlib seaborn mlxtend openpyxl jupyter
```

Then launch Jupyter:

```bash
jupyter notebook
```

Open `MSCS_634_Lab_6.ipynb` and run the cells from top to bottom.

The notebook automatically downloads the UCI Online Retail dataset if it is not already present in the `data` directory.
