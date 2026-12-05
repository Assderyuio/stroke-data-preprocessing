# Stroke Data Preprocessing

An educational Jupyter notebook for the preprocessing stage of a stroke-classification task. It prepares data for modeling but does not fit a classifier.

## Dataset

- Source: [Stroke Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/Stroke-prediction-dataset)
- CSV file: `healthcare-dataset-stroke-data.csv`
- The dataset contains 5,110 records and 12 columns. The Kaggle page notes that the dataset is for educational purposes.

The notebook loads the CSV from the current directory and does not download it automatically. The repository includes `healthcare-dataset-stroke-data.zip`, which contains the CSV. Extract `healthcare-dataset-stroke-data.csv` into the repository root, or download it from Kaggle and place it next to `Stroke_Assignment.ipynb`.

## Notebook workflow

- Inspect and visualize the data, including the `stroke` target.
- Handle the 201 missing values in `bmi` by filling them with the column mean.
- Split the data into training and test sets using an 80/20 stratified split (`random_state=42`).
- Fit `StandardScaler` on the continuous training features, then transform the training and test features.
- Apply SMOTE (`random_state=42`) to the training set only. In the dataset, 249 of 5,110 records have `stroke = 1` (about 4.87%), so the target classes are imbalanced.

## Evaluation note

The current notebook calculates the BMI mean before the train/test split, so the mean includes rows later used for testing. For leakage-safe evaluation, calculate the imputation value from the training data only and apply it to the test data.

## Run the notebook

1. Extract `healthcare-dataset-stroke-data.csv` from `healthcare-dataset-stroke-data.zip`, or download it from the Kaggle page above and place it in the repository root.
2. Install the notebook dependencies:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
   ```
3. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook Stroke_Assignment.ipynb
   ```

Run the cells from top to bottom. The notebook expects the CSV filename and location shown above.
