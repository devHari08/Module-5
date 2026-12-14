# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()` 

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class details:
    def __init__(self,name,age):
        self.name=name
        self.age=age
    def getname(self):
        print(self.name)        
    def getage(self):
        print(self.age)

class employee(details):
    def __init__(self,name,age,employee_id,department):
        super().__init__(name, age)
        self.employee_id=employee_id
        self.department=department
    def getemployeedetails(self):
        return f'Name: {self.name}, age: {self.age}, employee_id: {self.employee_id},department: {self.department}'

class patient(details):
    def __init__(self,name,age,patient_id,disease):
        super().__init__(name,age)
        self.patient_id=patient_id
        self.disease=disease
    def getpatientdetails(self):
        return f'Name: {self.name},age: {self.age}, patient_id: {self.patient_id}, disease: {self.disease}'

emp = employee("Arun", 30, "E101", "Engineering")
pat = patient("Meera", 45, "P202", "Flu")

print(emp.getemployeedetails())
print(pat.getpatientdetails())
```
## Sample Output
<img width="586" height="38" alt="image" src="https://github.com/user-attachments/assets/4235730e-abfb-476e-87bb-922d02ad1ee0" />

Result:
Successfully created details, employee and patient classes printed the collected information using the class methods.

