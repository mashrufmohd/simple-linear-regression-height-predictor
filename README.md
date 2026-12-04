# Height Prediction — Simple Linear Regression

A small machine-learning project that predicts a person's **Height** from their **Weight** using **Simple Linear Regression**. The exploratory analysis, data preprocessing, model training, evaluation, residual analysis, and visualizations are implemented in `hight_prediction.ipynb`.

## Dataset

The project uses `height-weight.csv`, with the following features:

- **Weight**: input feature
- **Height**: continuous prediction target

The CSV is loaded by the notebook and split into training and test sets for model evaluation.

## Methodology

1. Import and explore the dataset.
2. Separate `Weight` as the independent variable and `Height` as the target.
3. Split the data into training and testing sets.
4. Scale the weight values using `StandardScaler`.
5. Train a `LinearRegression` model.
6. Generate predictions for the test set.
7. Evaluate the model using MAE, MSE, RMSE, $R^2$, and adjusted $R^2$.
8. Visualize the regression line, residuals, and prediction behavior.

## Project Structure

```text
Hight_Weight_Project/
├── height-weight.csv
├── hight_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup

From the project root:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On macOS/Linux, activate with:

```bash
source .venv/bin/activate
```

## Usage

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `hight_prediction.ipynb` and run the cells in order. The notebook reads `height-weight.csv` from the project directory.

For a quick example in the notebook:

```python
from sklearn.linear_model import LinearRegression

regressor = LinearRegression()
regressor.fit(X_train_scaled, y_train)
y_pred_test = regressor.predict(X_test_scaled)
```

## Evaluation Metrics

The notebook assesses model quality using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- $R^2$ score
- Adjusted $R^2$ score

## Git

After reviewing changes:

```bash
git add .
git commit -m "Add height prediction project documentation"
git push
```
