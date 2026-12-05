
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

<img width="886" height="418" alt="Screenshot 2026-12-01 210516" src="https://github.com/user-attachments/assets/5f2050e7-7512-42d5-990c-29a819716653" />



## Output

<img width="591" height="162" alt="Screenshot 2026-12-01 210522" src="https://github.com/user-attachments/assets/ca16ee07-9595-4173-8d19-16030f940a8b" />

## Result
Thus, the Python program demonstrating the destructor using `__del__()` was executed successfully.

*Note: The exact time at which Python calls a destructor can depend on the Python implementation and object references. In this simple example, deleting the only reference normally triggers it immediately in CPython.*
