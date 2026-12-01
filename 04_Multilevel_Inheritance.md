# Multilevel Inheritance Example in Python

## Aim
To write a Python program using multilevel inheritance to get and display a person's name, age, and location.

## Algorithm
1. Define parent class `Parent` with a constructor to initialize the name.
2. Define child class `Child` that inherits `Parent`, uses `super()` and initializes age.
3. Define `Grandchild` that inherits `Child`, uses `super()` and initializes location.
4. Get name, age, and location from the user.
5. Create a `Grandchild` object and display all details.

## Program
```python
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name

class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age

class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location

name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

person = Grandchild(name, age, location)
print("\nPerson Details")
print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

## Sample Output
```text
Enter name: Joshua
Enter age: 20
Enter location: Chennai

Person Details
Name: Joshua
Age: 20
Location: Chennai
```

## Result
Thus, the Python program demonstrating multilevel inheritance was executed successfully.
