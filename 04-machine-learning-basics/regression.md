# Regression

## Definition (simple)
Regression predicts a number (like price) from input data.

## Why it matters
- Many real problems are “predict a number”.
- Teaches the basic ML workflow.

## What you will learn
- Features (inputs) and target (output)
- Training a model
- MAE (mean absolute error)

## Prerequisites (minimal)
- pandas basics

## Practice (do this)
Run in Colab:

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error

df = pd.DataFrame({
    "size": [50, 60, 70, 80, 90],
    "rooms": [1, 2, 2, 3, 3],
    "price": [100, 120, 150, 170, 200]
})

X = df[["size", "rooms"]]
y = df["price"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.4, random_state=1)

model = LinearRegression()
model.fit(X_train, y_train)

pred = model.predict(X_test)
print("pred:", pred)
print("MAE:", mean_absolute_error(y_test, pred))
```

## Mini exercise (check yourself)
- Add a new feature column and retrain.
- Change `test_size` and see what happens.

## Free resources (best only)
- Linear models (sklearn): https://scikit-learn.org/stable/modules/linear_model.html

## Next
- `classification.md`
