# Arithmetic Operations Using Multiple Inheritance in Python

## Aim
To write a Python program using multiple inheritance to perform addition, subtraction, and division.

## Algorithm
1. Define class `Calculation1` with a `Summation(a, b)` method.
2. Define class `Calculation2` with a `Subtraction(a, b)` method.
3. Define class `Derived` inheriting from both classes and add `Division(a, b)`.
4. Get two numbers from the user.
5. Create an object of `Derived` and display the three results.

## Program
```python
class Calculation1:
    def Summation(self, a, b):
        return a + b

class Calculation2:
    def Subtraction(self, a, b):
        return a - b

class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return "Division by zero is not possible"
        return a / b

a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

obj = Derived()
print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))
print("Division:", obj.Division(a, b))
```

## Sample Output
```text
Enter first number: 20
Enter second number: 5
Addition: 25.0
Subtraction: 15.0
Division: 4.0
```

## Result
Thus, the Python program demonstrating multiple inheritance to perform addition, subtraction, and division was executed successfully.
