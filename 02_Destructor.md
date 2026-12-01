# Destructor in Python

## Aim
To write a Python program to demonstrate a destructor using the `__del__()` method.

## Algorithm
1. Define a class named `Demo`.
2. Define `__init__()` to initialize `status` as `Alive` and print it.
3. Define `__del__()` to print a destruction message.
4. Create an object of `Demo`.
5. Delete the object using `del`.

## Program
```python
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is being destroyed")

obj = Demo()
del obj
```

## Output
```text
file:///C:/Users/joshua/OneDrive/Pictures/Screenshots%201/Screenshot%202026-12-01%20210522.png
```

## Result
Thus, the Python program demonstrating the destructor using `__del__()` was executed successfully.

*Note: The exact time at which Python calls a destructor can depend on the Python implementation and object references. In this simple example, deleting the only reference normally triggers it immediately in CPython.*
