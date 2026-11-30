# Day 11 – Python Fundamentals

## 1. What is Python?
Python is a high-level, general-purpose programming language used for automation, data analysis, visualization, web development, and machine learning.

## 2. Variables and data types
```python
name = "Mansi"       # str
age = 21             # int
price = 99.5         # float
is_active = True     # bool
```
Python is dynamically typed: a variable's type is determined at runtime.

## 3. Type conversion
```python
age_text = "21"
age_number = int(age_text)
price_text = str(99.5)
```
Common conversions include `int()`, `float()`, `str()`, and `bool()`.

## 4. Operators
- Arithmetic: `+`, `-`, `*`, `/`, `//`, `%`, `**`.
- Comparison: `==`, `!=`, `>`, `<`, `>=`, `<=`.
- Logical: `and`, `or`, `not`.
- Assignment: `=`, `+=`, `-=`, etc.

## 5. Conditional statements
```python
sales = 12000
if sales >= 10000:
    print("Target achieved")
else:
    print("Target not achieved")
```
Use `elif` for additional conditions.

## 6. Loops
```python
for number in range(1, 6):
    print(number)

count = 1
while count <= 5:
    print(count)
    count += 1
```
- `break` exits a loop.
- `continue` skips to the next iteration.

## 7. Functions
```python
def calculate_total(price, quantity):
    return price * quantity

total = calculate_total(100, 3)
```
Functions make code reusable and easier to test.

## 8. Input and output
- `print()` displays output.
- `input()` reads text from the user.
- Use `int()` or `float()` when numeric input is required.

## 9. Comments and indentation
Use `#` for a single-line comment. Python uses indentation to define code blocks; keep indentation consistent.

## Practice
Write a program that accepts product price and quantity, calculates total cost, and prints a discount category using if/elif/else.
