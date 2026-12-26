# U.S. Wholesale Sales and Inventory

An exploratory analysis of 34 months of U.S. wholesale data, comparing durable and nondurable goods. The project looks at market size, growth, inventory-to-sales ratios and unusual monthly changes to identify useful benchmarks for inventory and commercial planning.

## Main findings
- Nondurable goods generated about 4% more cumulative sales, but durable goods had higher monthly sales by October 2026.
- Durable inventory-to-sales decreased from 1.84 to 1.49 as sales grew faster than inventories.
- Durable monthly sales growth remained higher even after screening unusual observations with the IQR rule.

These are descriptive, market-level results. The notebook explains the limitations and the company-level evidence needed before taking action.

## Run the notebook
1. Clone or download this repository, then open a terminal in the project directory.
2. Install the dependencies with `python -m pip install -r requirements.txt`.
3. Open `P01_Wholesale_Sales_Inventory.ipynb` in Jupyter Notebook and run all cells.

The charts use my Python package [Farinam Lab](https://pypi.org/project/farinam-lab/). The package is installed without a version pin. All 54 code cells were independently executed in order in a fresh IPython process using Python 3.12.16 and Farinam Lab 0.5.0. The Kaggle notebook was also rerun successfully after the import compatibility update. This is a validation record, not a package version pin.

## Data
The bundled CSV contains the snapshot used for the notebook: January 2024 through October 2026, monthly, seasonally adjusted, in nominal millions of USD. The series are from the U.S. Census Bureau's *Monthly Wholesale Trade: Sales and Inventories*, available via FRED:

- [Durable sales — S423SMM144SCEN](https://fred.stlouisfed.org/series/S423SMM144SCEN)
- [Nondurable sales — S424SMM144SCEN](https://fred.stlouisfed.org/series/S424SMM144SCEN)
- [Durable inventories — I423IMM144SCEN](https://fred.stlouisfed.org/series/I423IMM144SCEN)
- [Nondurable inventories — I424IMM144SCEN](https://fred.stlouisfed.org/series/I424IMM144SCEN)

FRED lists the series as public domain, citation requested. Source releases can revise the historical observations; the snapshot is included for reproducibility. The Census Bureau does not endorse the analysis or its conclusions.

## Kaggle
- [Analysis notebook](https://www.kaggle.com/code/farinamfoghi/u-s-wholesale-sales-and-inventory-eda)
- [Reproducible dataset](https://www.kaggle.com/datasets/farinamfoghi/u-s-wholesale-sales-and-inventory-20242026)

## Licensing

- **Original analysis code:** the original executable code in `P01_Wholesale_Sales_Inventory.ipynb` is licensed under the [MIT License](LICENSE), copyright 2026 Farinam Foghi. You may reuse and modify that code under its terms. The license excludes notebook prose and outputs, datasets, images, and third-party code and dependencies (including Farinam Lab), which retain their respective terms.
- **Data:** the bundled CSV is a snapshot of the U.S. Census Bureau/FRED series described above, not MIT-licensed project code. FRED lists these series as public domain, citation requested. The source attribution and provenance above continue to apply.
