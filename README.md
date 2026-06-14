# hello-utils

A small collection of Python utility functions.

## Functions

- `greet(name)` — returns a personalised greeting string
- `add(a, b)` — returns the sum of two numbers
- `is_palindrome(s)` — checks whether a string is a palindrome

## Usage

```python
from utils import greet, add, is_palindrome

print(greet("world"))        # Hello, world!
print(add(2, 3))             # 5
print(is_palindrome("racecar"))  # True
```

## Running tests

```bash
python -m pytest tests/
```
