# Cognifyz Data Science Internship

## Overview
This repository contains the completed tasks for the Cognifyz Data Science Internship. The internship involves performing various data analysis and feature engineering tasks on a provided restaurant dataset.

## Dataset
The project uses the provided `Dataset .csv` file, which contains information on over 9,500 restaurants, including cuisines, aggregate ratings, geographic locations, and service availability.

## Completed Levels

### Level 1
1. **Data Exploration and Preprocessing**: Initial dataset loading, summary statistics, and missing value handling.
2. **Descriptive Analysis**: Statistical summaries of categorical variables (like top cities and cuisines).
3. **Geospatial Analysis**: Visualization of restaurant locations on maps and rating variations across locations.

**Notebook**: [`level-1/Cognifyz_Level_1.ipynb`](level-1/Cognifyz_Level_1.ipynb)

### Level 2
1. **Table Booking and Online Delivery**: Analysis of restaurant service availability and its relationship to ratings.
2. **Price Range Analysis**: Exploration of price range distributions and average ratings.
3. **Feature Engineering**: Creating new analytical features (like name/address length) and encoding categorical flags.

**Notebook**: [`level-2/Cognifyz_Level_2.ipynb`](level-2/Cognifyz_Level_2.ipynb)

## Technologies
- **Python**
- **Pandas** (Data manipulation)
- **NumPy** (Numerical operations)
- **Matplotlib** & **Seaborn** (Data visualization)
- **Jupyter Notebook** (Interactive analysis)

## Project Structure
```
Cognifyz x Data Science/
├── Dataset .csv
├── Data Science.pdf
├── level-1/
│   └── Cognifyz_Level_1.ipynb
├── level-2/
│   └── Cognifyz_Level_2.ipynb
├── outputs/
│   └── figures/
│       ├── level-1/
│       └── level-2/
├── README.md
└── requirements.txt
```

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Ensure `Dataset .csv` is present in the root directory.
3. Open the notebooks using Jupyter: `jupyter notebook`
4. The notebooks already contain executed outputs, but you can re-run them sequentially to reproduce the analyses.

## Key Findings
- The dataset consists of 9,551 restaurants.
- **Top City**: New Delhi (5,473 restaurants).
- **Most Common Cuisine**: North Indian.
- **Table Booking**: Available in ~12.12% of restaurants. Restaurants with table bookings tend to have higher average ratings (3.44 vs 2.56).
- **Online Delivery**: Available in ~25.66% of restaurants.
- **Price Range**: The most common price range category is 1. The highest average ratings are associated with the 'Dark Green' rating color.

## Visualizations
Generated visualization figures are stored under:
- `outputs/figures/level-1/`
- `outputs/figures/level-2/`

## Notebook reproducibility checklist

Before rerunning a notebook, confirm that the dataset is available at the documented path and that the required packages are installed. Execute cells in order from a clean kernel so derived columns are not accidentally inherited from an earlier session. When changing preprocessing or feature engineering, regenerate dependent charts and update the written findings to match the new outputs.

## Analysis interpretation checks

Before presenting a chart or written conclusion from the restaurant dataset, check the denominator and the data treatment behind the result:

- Report the number of non-null records used for each metric, not only the full dataset row count.
- Compare groups using the same rating and missing-value rules.
- Distinguish a correlation or group difference from a causal explanation.
- Label category encodings and rating bands clearly so chart colors are not mistaken for numeric values.
- Re-run the relevant notebook cells from a clean kernel after changing preprocessing, then confirm that the narrative matches the regenerated figures.

## Notebook hand-off checklist

Before sharing a notebook as a completed internship task:

- Restart the kernel and run all cells in order.
- Confirm that the notebook does not depend on a local absolute file path.
- Keep exploratory scratch cells separate from the final analysis flow.
- Add axis labels, units, and useful titles to every chart.
- Ensure each conclusion points to a result visible in the notebook and does not overstate what the data establishes.

## Dataset lineage notes

For each notebook result, record the source dataset file, row count before filtering, filters applied, and any derived columns used. This makes charts and summary statistics easier to reproduce and prevents conclusions from becoming detached from the data preparation steps.

## Geographic analysis sanity checks

Before interpreting location-based restaurant patterns:

- Check latitude and longitude ranges and identify missing or invalid coordinates.
- Inspect whether multiple records share the same coordinates unexpectedly.
- Confirm that geographic comparisons use a consistent distance or region definition.
- Avoid interpreting coordinate clusters without checking sample sizes.
- Separate map display filters from the dataset used for statistical calculations.
- State the geographic coverage and limitations alongside any location-based conclusion.

## Rating distribution interpretation

When analyzing restaurant ratings, inspect the distribution before comparing averages:

- Count records in each rating band and identify sparse groups.
- Check whether missing ratings are excluded or represented as a separate category.
- Compare medians and spread where a few extreme values may affect the mean.
- Keep sample size visible when comparing cuisines or locations.
- Avoid treating small differences as meaningful without supporting evidence.
- State the rating field and filtering rules used in the analysis.


## Missing-Value Analysis

Measure missingness by column and, where useful, by relevant data segment before selecting an imputation or exclusion strategy. Distinguish genuinely absent values from invalid placeholders and preserve a record of transformations. Compare summary statistics before and after treatment to identify unintended distortions.
