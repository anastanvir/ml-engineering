# Classification

## Definition (simple)
Classification predicts a category (like spam/not spam, cat/dog) from input data.

## Why it matters
- Many business problems are yes/no or multiple classes.
- Teaches metrics like accuracy and precision.

## What you will learn
- Labels/classes
- Train/test split
- Accuracy

## Prerequisites (minimal)
- Regression lesson (recommended)

## Practice (do this)
Run in Colab:

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

df = pd.DataFrame({
    "hours_studied": [1, 2, 3, 4, 5, 6],
    "passed": [0, 0, 0, 1, 1, 1]
})

X = df[["hours_studied"]]
y = df["passed"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.33, random_state=1)

model = LogisticRegression()
model.fit(X_train, y_train)

pred = model.predict(X_test)
print("pred:", pred)
print("accuracy:", accuracy_score(y_test, pred))
```

## Mini exercise (check yourself)
- Add a second feature (example: `sleep_hours`).
- Try changing the labels to 3 classes.

## Free resources (best only)
- Classification metrics: https://scikit-learn.org/stable/modules/model_evaluation.html

## Next
- `metrics.md`
