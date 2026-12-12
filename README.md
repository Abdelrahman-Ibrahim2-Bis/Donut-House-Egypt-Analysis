# Donut House Egypt Performance Analysis

An interactive sales and branch-performance analysis for a **simulated Donut House Egypt dataset**. The Jupyter notebook builds an executive dashboard and a branch explorer to help demonstrate how sales, profitability, targets, product mix, and delivery performance can be monitored.

> **Data note:** This project generates synthetic data in the notebook; it does not contain actual Donut House Egypt business records. Results are illustrative and should not be interpreted as company-reported performance.

## Business problem

How can a multi-branch donut business track performance across locations, sales channels, and product categories, and identify areas that may need attention? The dashboard brings core metrics together to support comparisons of actual sales against targets, branch contributions, product mix, profitability, returns, and delivery timeliness.

## Dataset

The notebook generates **32,644 synthetic order records** covering **January 2025 through June 2026**. Each run uses a fixed random seed for the generated orders. The data includes five branches—Nasr City, Zamalek, Smouha, Mansoura, and Tanta—and the Walk-in, Delivery, and Catering channels.

The 17 fields cover order and date identifiers, branch and region, channel and category, quantity, gross sales, discounts, net sales, cost of goods sold, gross profit, delivery minutes, return status, and late-delivery status. Monthly branch sales targets are generated separately for comparison.

## Tools and methods

- **Python** for data generation and analysis
- **NumPy** and **Pandas** for random sampling, data preparation, and aggregation
- **Plotly** for interactive charts and the HTML dashboard
- **ipywidgets** for the branch selector in the notebook
- **Jupyter Notebook** for running and exploring the analysis

**Visualization note:** The notebook currently uses Plotly, not Matplotlib.

## Key insights

The headline figures below are calculated from the notebook's synthetic dataset and are included to illustrate the dashboard's findings:

- **32,644 orders** generated **20.06 million** in net sales and **14.68 million** in gross profit (a **73.20%** gross margin).
- Walk-in generated the largest share of net sales (**55.04%**), followed by Delivery (**28.96%**) and Catering (**15.99%**).
- Donut Boxes accounted for the largest product-category share (**52.45%** of net sales).
- Nasr City had the highest total branch sales (**5.42 million**); Tanta had the highest target achievement (**100.57%**). Branch target achievement ranged from **98.79% to 100.57%**.
- Delivery averaged **34.24 minutes**; **15.52%** of delivery orders exceeded 45 minutes. The generated return rate was **2.34%**.

## Run the notebook

1. Clone or download this repository and open a terminal in its root directory.
2. Install the notebook dependencies:

   ```bash
   python -m pip install numpy pandas plotly ipywidgets notebook
   ```

3. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook "Donut_House_Egypt_–_Performance_Studio.ipynb"
   ```

4. Run the cells from top to bottom. The executive dashboard is displayed inline and exported as `executive_dashboard.html` in the notebook's working directory. Use the branch selector to explore individual locations.

You can also open the notebook in Google Colab:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Abdelrahman-Ibrahim2-Bis/Donut-House-Egypt-Analysis/blob/main/Donut_House_Egypt_%E2%80%93_Performance_Studio.ipynb)

## Suggested folder structure

The repository currently keeps the notebook in its root. The following structure is a suggestion for organizing future files; the notebook generates its data in memory, so no input dataset is currently required.

```text
.
├── data/                 # Source data, if added later
├── notebooks/
│   └── Donut_House_Egypt_–_Performance_Studio.ipynb
├── outputs/
│   └── executive_dashboard.html
└── README.md
```

If you adopt this layout, move the notebook and update its HTML export path to `outputs/executive_dashboard.html`.

## Repository metadata suggestion

**Description:** Interactive sales and branch-performance analysis for a simulated Donut House Egypt dataset using Python.

**Topics:** `sales-analysis` `business-intelligence` `data-analytics` `pandas` `plotly` `jupyter-notebook` `egypt`
