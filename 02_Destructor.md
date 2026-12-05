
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

<img width="591" height="162" alt="Screenshot 2026-12-01 210522" src="https://github.com/user-attachments/assets/ca16ee07-9595-4173-8d19-16030f940a8b" />

## Result
Thus, the Python program demonstrating the destructor using `__del__()` was executed successfully.

*Note: The exact time at which Python calls a destructor can depend on the Python implementation and object references. In this simple example, deleting the only reference normally triggers it immediately in CPython.*
