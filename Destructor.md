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

```python
class Demo:
    def __init__(self):
        self.status = "Alive"
        print("Status:", self.status)

    def __del__(self):
        print("Destructor called: Demo object is being destroyed.")

obj = Demo()
del obj
```

## 🧪 Output

```text
Status: Alive
Destructor called: Demo object is being destroyed.
```

## Result

Thus, the Python program demonstrating a constructor and destructor in Python was written, executed, and verified successfully.
