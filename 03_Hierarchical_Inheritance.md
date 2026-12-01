# Hierarchical Inheritance in Python

## Aim
To write a Python program using hierarchical inheritance to input and display employee and patient details.

## Algorithm
1. Create a base class `Details` to store name and age.
2. Create derived class `Employee` and add employee ID and department.
3. Create derived class `Patient` and add patient ID and disease.
4. Get employee and patient details from the user.
5. Display the collected details.

## Program
```python
class Details:
    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))

class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)

class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def displayPatientDetails(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

employee = Employee()
print("Enter Employee Information")
employee.getEmployeeDetails()

patient = Patient()
print("\nEnter Patient Information")
patient.getPatientDetails()

employee.displayEmployeeDetails()
patient.displayPatientDetails()
```

## Sample Output
```text
Enter Employee Information
Enter name: Arun
Enter age: 30
Enter employee ID: E101
Enter department: Accounts

Enter Patient Information
Enter name: Ravi
Enter age: 45
Enter patient ID: P201
Enter disease: Fever

Employee Details
Name: Arun
Age: 30
Employee ID: E101
Department: Accounts

Patient Details
Name: Ravi
Age: 45
Patient ID: P201
Disease: Fever
```

## Result
Thus, the Python program demonstrating hierarchical inheritance was executed successfully.
