# Wholesale Customer Intelligence Decision Support System

A data-driven Decision Support System (DSS) designed to analyze wholesale customer purchasing behavior, prioritize high-value customers, and support data-driven sales decisions using a Greedy Heuristic Algorithm.

## 👀 View it
- **Just read it:** open [`Wholesale_Customer_Intelligence_DSS_Final.ipynb`](Wholesale_Customer_Intelligence_DSS_Final.ipynb). The code and its results show right on the page.
- **Run it in your browser (no install):** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/w3d8/Wholesale-Customer-Intelligence-Decision-Support-System-/blob/main/Wholesale_Customer_Intelligence_DSS_Final.ipynb) then choose **Runtime → Run all**. The dataset loads automatically.


## Project Overview
This project analyzes the Wholesale Customers dataset to identify and prioritize high-value customers based on their historical annual spending across six product categories.

The system applies a Greedy Heuristic Algorithm to rank customers and select priority customers under different sales-visit capacity scenarios.

## Project Objectives
- Analyze customer purchasing patterns across six product categories.
- Identify customers with the highest historical spending.
- Rank customers based on their total annual spending.
- Select priority customers under different sales-visit capacity scenarios (K = 5, 10, and 20).
- Support sales resource allocation and customer prioritization.

## Methodology
The project follows a data-driven analytical approach:
Data Loading and Preparation: Load and process the wholesale customer dataset using Python and Pandas.
Customer Analysis: Examine customer spending across the six product categories.
Customer Prioritization: Apply a Greedy Heuristic Algorithm to rank customers based on their total spending.
Decision Support: Evaluate customer selection under different visit-capacity scenarios.

## Dataset
The project uses the Wholesale Customers dataset, which contains customer spending records across six product categories:
- Fresh
- Milk
- Grocery
- Frozen
- Detergents_Paper
- Delicassen
  
The dataset is stored in the data/ directory.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- Greedy Heuristic Algorithm
- Data Analysis
- Decision Support Systems

## Project Structure
```
wholesale-customer-intelligence-dss/
│
├── README.md
├── Wholesale_Customer_Intelligence_DSS_Final.ipynb
│
└── data/
    └── Wholesale customers data.csv
```

## How to Run
1. Click **Code → Download ZIP** on this page and extract it.
2. Open `Wholesale_Customer_Intelligence_DSS_Final.ipynb` in Jupyter Notebook or VS Code.
3. Run the cells in order. The dataset loads from the `data/` folder, or from this repository if the folder is missing.

## Expected Outcome
The system generates a ranked list of high-value customers and supports sales prioritization by identifying customers with the highest combined historical spending under different visit-capacity constraints.
