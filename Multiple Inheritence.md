# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
class calculation1:
    def summation(self,a,b):
        self.a=a
        self.b=b
        return self.a+self.b

class calculation2:
    def subtraction(self,a,b):
        self.a=a
        self.b=b
        return self.a-self.b

class derived(calculation1,calculation2):
    def divison(self,a,b):
        self.a=a
        self.b=b
        return self.a/self.b

a=int(input('enter num 1: '))
b=int(input('enter num 2: '))
obj=derived()
print(obj.summation(a,b))
print(obj.subtraction(a,b))
print(obj.divison(a,b))
    
    

```
## Output Example
<img width="170" height="115" alt="image" src="https://github.com/user-attachments/assets/beb20731-969d-49c9-9a83-be19d63f7cc7" />

