# Day 12 – Python Data Structures and Functions

## 1. Lists
Ordered, mutable collections that allow duplicates.
```python
products = ["Laptop", "Phone", "Tablet"]
products.append("Watch")
products[0]       # Laptop
```
Useful methods: `append`, `extend`, `insert`, `remove`, `pop`, `sort`, `reverse`.

## 2. Tuples
Ordered, immutable collections. Useful for values that should not be changed.
```python
coordinates = (10, 20)
```

## 3. Sets
Unordered collections of unique elements.
```python
cities = {"Delhi", "Ludhiana", "Delhi"}
# duplicate values are stored only once
```
Useful for removing duplicates and set operations such as union and intersection.

## 4. Dictionaries
Store key-value pairs.
```python
employee = {"name": "Aman", "department": "IT"}
employee["salary"] = 40000
employee.get("name")
```
Keys are unique. Use `.keys()`, `.values()`, and `.items()` to access contents.

## 5. Indexing and slicing
- Indexing accesses one item, e.g. `products[0]`.
- Slicing accesses a range, e.g. `products[0:2]`.
- Negative indexes count from the end.

## 6. Functions
```python
def average(values):
    return sum(values) / len(values)
```
A function can accept parameters and return a result. Use descriptive names and handle edge cases such as an empty list.

## 7. Default and keyword arguments
```python
def greet(name, message="Hello"):
    return f"{message}, {name}"

greet(name="Mansi")
```

## 8. List comprehensions
A concise way to create lists:
```python
squares = [n * n for n in range(1, 6)]
large_values = [x for x in [2, 8, 12] if x > 5]
```

## 9. Useful built-ins
`len`, `sum`, `min`, `max`, `sorted`, `enumerate`, `zip`, `range`, `type`.

## Practice
Create a list of order amounts, calculate the total and average, remove duplicates using a set, and store customer details in a dictionary.
