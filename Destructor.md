# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
```
class demo:
    def __init__(self,status='Alive'):
        self.status=status
        print(self.status)
    def __del__(self):
        print('The object is being destroyed')
obj=demo()
del obj

```
## 🧪 Output
<img width="285" height="43" alt="image" src="https://github.com/user-attachments/assets/85ab62bb-cad1-4652-b2c0-c452050e0d4c" />

## Result
Successfully created the class and defined the initiator and destructor and ran it successfully.
