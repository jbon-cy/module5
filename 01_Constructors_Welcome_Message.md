# Constructors in Python: Welcome Message with Student Name

## Aim
To write a Python program that creates a `Student` class with a default constructor and displays a welcome message with the student's name.

## Algorithm
1. Get the student's name from the user.
2. Define a `Student` class with a default constructor.
3. Store the name in the instance variable `self.a`.
4. Define `show()` to display the constructor message and welcome message.
5. Create an object and call `show()`.

## Program
```python
class Student:
    def __init__(self):
        self.a = input("Enter student name: ")

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

s = Student()
s.show()
```

## Output
```text
Enter student name: Joshua
This is non-parameterized constructor
Welcome Joshua
```

## Result
Thus, the Python program using a default (non-parameterized) constructor to display the student's welcome message was executed successfully.
