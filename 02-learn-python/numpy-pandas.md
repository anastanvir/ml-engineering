# NumPy and pandas (data tools)

## Definition (simple)
- NumPy helps you work with numbers in arrays (fast).
- pandas helps you work with tables (rows and columns).

## Why it matters
- Most ML datasets are tables.
- pandas is the standard tool for cleaning data.

## What you will learn
- Arrays and DataFrames
- Filtering rows
- Handling missing values

## Prerequisites (minimal)
- Python basics

## Practice (do this)
Run in Colab:

```python
import numpy as np
import pandas as pd

arr = np.array([1, 2, 3])
print(arr * 10)

df = pd.DataFrame({
    "age": [18, 22, 35, None],
    "income": [100, 200, 300, 400]
})
print(df)

print(df["age"].fillna(df["age"].mean()))
print(df[df["income"] >= 300])
```

## Mini exercise (check yourself)
- Create a DataFrame with 3 columns and 5 rows.
- Filter only rows where one column is greater than a value.

## Free resources (best only)
- pandas getting started: https://pandas.pydata.org/docs/getting_started/index.html
- NumPy quickstart: https://numpy.org/doc/stable/user/quickstart.html

## Next
- `../03-math-essentials/essentials.md`
