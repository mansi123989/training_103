# Day 13 – NumPy Fundamentals

## 1. What is NumPy?
NumPy is a Python library for efficient numerical computing. Its main structure is the multidimensional `ndarray`.

```python
import numpy as np
values = np.array([10, 20, 30, 40])
```

## 2. Why use NumPy?
- Efficient operations on arrays.
- Supports multidimensional data.
- Provides mathematical and statistical functions.
- Forms the foundation for many data-science libraries.

## 3. Creating arrays
```python
np.array([1, 2, 3])
np.zeros((2, 3))
np.ones((2, 2))
np.arange(0, 10, 2)
np.linspace(0, 1, 5)
```

## 4. Array attributes
- `array.ndim`: number of dimensions.
- `array.shape`: size along each dimension.
- `array.size`: total number of elements.
- `array.dtype`: element data type.

## 5. Indexing and slicing
```python
a = np.array([10, 20, 30, 40])
a[0]
a[1:3]
```
For 2D arrays use `a[row, column]`.

## 6. Vectorized operations
```python
a = np.array([1, 2, 3])
a * 10
a + np.array([4, 5, 6])
```
Operations apply element by element without manually writing a loop.

## 7. Aggregation and statistics
- `np.sum(a)`, `np.mean(a)`.
- `np.median(a)`, `np.min(a)`, `np.max(a)`.
- `np.std(a)`, `np.var(a)`.

## 8. Reshaping and filtering
```python
a = np.arange(6)
a.reshape(2, 3)
a[a > 2]
```
The requested reshape must preserve the total number of elements.

## 9. Broadcasting
Broadcasting allows operations on arrays with compatible shapes, often without explicitly copying data. Incompatible shapes raise an error.

## Practice
Create a NumPy array of monthly sales. Calculate total, mean, maximum, standard deviation, and select months where sales exceed the mean.
