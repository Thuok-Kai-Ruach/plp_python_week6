# Week 6 Assignment: Safe Functions

## Files

- **safe_tools.py** – Contains three safe functions: `safe_divide()`, `safe_number()`, and `get_field()`. Each function uses `try` and `except` to handle errors without crashing.
- **README.md** – Describes the assignment, the Python file, and why error handling is important.

## Why can the if check not catch abc on its own?

An `if` statement can check conditions, but it cannot automatically catch errors that happen when converting invalid text into an integer. When Python tries to convert `"abc"` using `int()`, it raises a `ValueError`. We use `try` and `except ValueError` to handle this error safely.