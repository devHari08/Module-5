# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program

```
a=str(input('Enter the student name: '))
class student:
    def __init__(self):
        self.a=a
    def show(self):
        print(self.a)

obj=student()
obj.show()
```
## Output
<img width="267" height="41" alt="image" src="https://github.com/user-attachments/assets/2221ea06-9825-47ac-8c71-42fdc3c6f277" />

## Result
Successfully wrote a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.
