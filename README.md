# Stroke Data Preprocessing

An educational Jupyter notebook for exploring and preprocessing the Kaggle Stroke Prediction Dataset for a stroke-classification workflow.

## Dataset

- Source: [Stroke Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/Stroke-prediction-dataset)
- CSV file: `healthcare-dataset-stroke-data.csv`
- The dataset contains 5,110 records and 12 columns. The Kaggle page notes that the dataset is for educational purposes.

The notebook loads the CSV from the current directory and does not download it automatically. The repository includes a compressed data archive containing the CSV; extract `healthcare-dataset-stroke-data.csv` into the repository root, or download it from Kaggle and place it next to `Stroke_Assignment.ipynb`.

## Notebook workflow

- Inspect and visualize the data, including the `stroke` target.
- Handle the 201 missing values in `bmi` by filling them with the column mean.
- Split the data into training and test sets using an 80/20 stratified split (`random_state=42`).
- Fit `StandardScaler` on the numerical training features, then transform the training and test features.
- Apply SMOTE (`random_state=42`) to the training set only. In the dataset, 249 of 5,110 records have `stroke = 1` (about 4.87%), so the target classes are imbalanced.

## Run the notebook

1. Extract `healthcare-dataset-stroke-data.csv` from the repository's compressed archive, or download it from the Kaggle page above and place it in the repository root.
2. Install the notebook dependencies:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
   ```

3. Start Jupyter and open the notebook:

   ```bash
   jupyter notebook Stroke_Assignment.ipynb
   ```

Run the cells from top to bottom. The notebook expects the CSV filename and location shown above.