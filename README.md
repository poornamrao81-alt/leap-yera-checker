# leap-yera-checker
this is new python code that exactly tell us leap year.this is to check whether the given year is  a leap year or not.
# 🌟 Leap Year Checker

A simple Python project that checks whether a given year is a **Leap Year** or **Not a Leap Year**. 📅

## 🚀 About the Project

This program takes a year as input from the user and uses Python conditions to determine whether it is a leap year.

A leap year has **366 days instead of 365 days**, with an extra day added to February.

## 🧠 How Does It Work?

The program follows these rules:

- A year divisible by **400** is a Leap Year.
- A year divisible by **4** but not divisible by **100** is also a Leap Year.
- All other years are **Not Leap Years**.

### Examples:

| Year | Result |
|------|--------|
| 2024 | Leap Year ✅ |
| 2023 | Not a Leap Year ❌ |
| 2000 | Leap Year ✅ |
| 1900 | Not a Leap Year ❌ |

## 💻 Python Code

```python
year = int(input("Enter a year: "))

if (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0):
    print(year, "is a Leap Year")
else:
    print(year, "is not a Leap Year")
