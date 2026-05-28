# Math Essentials (only what you need)

## Definition (simple)
Math for ML is mainly about understanding data and how models change numbers to reduce mistakes.

## Why it matters
- Helps you understand why training works.
- Helps you debug when a model behaves strangely.

## What you will learn
- Mean/variance
- Probability basics
- Vectors/matrices
- Gradient idea (how learning updates weights)

## Prerequisites (minimal)
- Basic arithmetic

## Main idea (short)
Many ML models try to minimize error:
1. Make a prediction
2. Measure error
3. Adjust parameters to reduce error

## Practice (do this)
Run in Colab:

```python
import numpy as np
x = np.array([1, 2, 3, 4, 5])
print("mean", x.mean())
print("var", x.var())
```

## Mini exercise (check yourself)
- Compute the mean of `[10, 20, 30]` by hand.
- Explain variance in one sentence.

## Free resources (best only)
- Khan Academy: https://www.khanacademy.org/
- 3Blue1Brown linear algebra: https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr

## Next
- `../04-machine-learning-basics/overview.md`
