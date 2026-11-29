# B3 data: Women's E-Commerce Clothing Reviews

- **Source:** Kaggle, "Women's E-Commerce Clothing Reviews", https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews (licence as stated on the dataset page).
- **File used:** `Womens Clothing E-Commerce Reviews.csv` (23,486 raw reviews).
- **Target:** `Rating` (1 to 5 stars).
- **Text input:** review `Title` and `Review Text`, joined into `combined_review`.
- `Recommended IND` is not used, because it is filled in together with the rating and would leak the answer.

## How to get it

The CSV is **not** stored in this repository. Download it from the Kaggle page above, then upload it when the notebook asks for it (Colab `files.upload()`), or place it next to the notebook and run locally.

## Preprocessing in the notebook

- Drop rows with missing review text; set missing titles to empty.
- Merge title and text; drop duplicate (text, rating) pairs. This leaves 22,637 reviews.
- Stratified split 70/15/15: train 15,845 / validation 3,396 / test 3,396. Seed 42.

## Files the notebook writes

`B3_model_validation_results.csv`, `B3_class_weight_results.csv`, `B3_ablation_test_results.csv`, `B3_misclassified_reviews.csv`, `B3_final_test_summary.csv`
