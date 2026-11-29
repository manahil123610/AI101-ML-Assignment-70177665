# A2 data: Concrete Compressive Strength

- **Source:** UCI Machine Learning Repository, "Concrete Compressive Strength" (dataset id 165), https://archive.ics.uci.edu/dataset/165. Licence: CC BY 4.0, as listed on the UCI page.
- **Citation:** Yeh, I-C. (1998). Modeling of strength of high-performance concrete using artificial neural networks. *Cement and Concrete Research*, 28(12), 1797-1808.
- **Size:** 1,030 samples, 8 numeric input features, 1 target. No missing values.
- **Features:** Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate, Fine Aggregate (kg/m3) and Age (days).
- **Target:** compressive strength (MPa).
- **Engineered features:** water/cement ratio and log(1 + age).

## How to get it

No data file is stored in this repository. The notebook downloads it automatically:

```python
!pip install ucimlrepo
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
```

## Split and seed

Random 80/20 train/test split (824 / 206 samples), seed 42. Tuning uses 5-fold shuffled CV on the training set only.

## Files the notebook writes

`feature_engineering_cv_comparison.csv`, `final_test_results.csv`, `error_analysis.csv`
