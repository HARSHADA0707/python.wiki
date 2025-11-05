# Conditions in Python (if, elif, else)

Conditions let your program **make decisions**.  
They check whether something is **True or False** and run code based on the result.

---

## 1. The `if` Statement

Use `if` to run code only when a condition is **True**.

```python
age = 14

if age >= 13:
    print("You are a teenager.")

age = 10

if age >= 13:
    print("You are a teenager.")
else:
    print("You are not a teenager.")


score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: D")
