# Python Crash Course (for ML)

## Definition (simple)
Python is a language used to tell a computer what to do. In ML, Python is used to load data, train models, and test results.

## Why it matters
- Most ML tutorials and jobs use Python.
- You can run Python for free in a browser using Colab.

## What you will learn
- Variables, loops, functions
- Lists and dictionaries
- Using notebooks (Colab)

## Prerequisites (minimal)
- None

## Main idea (short)
Python runs line by line. You store values in variables, repeat work with loops, and reuse logic with functions.

## Practice (do this)
Run in Colab:

```python
x = 10
y = 3
print("sum:", x + y)

names = ["Asha", "Omar", "Li"]
for n in names:
    print(n)

def square(a):
    return a * a

print(square(5))
```

## Mini exercise (check yourself)
- Make a list of 5 numbers and print only the even ones.
- Write a function `mean(nums)` that returns the average.

## Free resources (best only)
- Official Python tutorial: https://docs.python.org/3/tutorial/

## Next
- `../02-learn-python/numpy-pandas.md`
