# Module-5 — Python Lab Record Programs

Complete Python programs, verified outputs, and results for **Module-5**.

## Exercises

1. [Constructors : Welcome Message with Student Name](./Constructors%20%3A%20Welcome%20Message%20with%20Student%20Name.md)
2. [Destructor](./Destructor.md)
3. [Heirarchical_Inheritence](./Heirarchical_Inheritence.md)
4. [Multilevel_Inheritence](./Multilevel_Inheritence.md)
5. [Multiple Inheritence](./Multiple%20Inheritence.md)

---

## 1. Constructors : Welcome Message with Student Name

### Aim

To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

### Program

```python
class Student:
    def __init__(self):
        self.a = input("Enter student name: ")

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome,", self.a)


s = Student()
s.show()
```

### Output

```text
Enter student name: Mano
This is non-parameterized constructor
Welcome, Mano
```

### Result

Thus, the Python program demonstrating a non-parameterized default constructor in the Student class was written, executed, and verified successfully.

---

## 2. Destructor

### Program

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

### Output

```text
Status: Alive
Destructor called: Demo object is being destroyed.
```

### Result

Thus, the Python program demonstrating a constructor and destructor in Python was written, executed, and verified successfully.

---

## 3. Heirarchical_Inheritence

### Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

### Program

```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print(f"Employee Name: {self.getName()}, Age: {self.getAge()}, ID: {self.employee_id}, Department: {self.department}")


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print(f"Patient Name: {self.getName()}, Age: {self.getAge()}, ID: {self.patient_id}, Disease: {self.disease}")


e_name = input("Enter employee name: ")
e_age = int(input("Enter employee age: "))
e_id = input("Enter employee ID: ")
e_dept = input("Enter employee department: ")
emp = Employee(e_name, e_age, e_id, e_dept)

p_name = input("Enter patient name: ")
p_age = int(input("Enter patient age: "))
p_id = input("Enter patient ID: ")
p_disease = input("Enter patient disease: ")
pat = Patient(p_name, p_age, p_id, p_disease)

print("\n--- Employee Details ---")
emp.getEmployeeDetails()
print("--- Patient Details ---")
pat.getPatientDetails()
```

### Output

```text
Enter employee name: Arun
Enter employee age: 28
Enter employee ID: E101
Enter employee department: IT
Enter patient name: Kumar
Enter patient age: 35
Enter patient ID: P202
Enter patient disease: Fever

--- Employee Details ---
Employee Name: Arun, Age: 28, ID: E101, Department: IT
--- Patient Details ---
Patient Name: Kumar, Age: 35, ID: P202, Disease: Fever
```

### Result

Thus, the Python program demonstrating hierarchical inheritance for Employee and Patient details was written, executed, and verified successfully.

---

## 4. Multilevel_Inheritence

### Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

### Program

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
print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

### Output

```text
Enter name: Mano
Enter age: 18
Enter location: Chennai
Name: Mano
Age: 18
Location: Chennai
```

### Result

Thus, the Python program demonstrating multilevel inheritance using Parent, Child, and Grandchild classes was written, executed, and verified successfully.

---

## 5. Multiple Inheritence

### Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

### Program

```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

calc = Derived()
print("Summation:", calc.Summation(num1, num2))
print("Subtraction:", calc.Subtraction(num1, num2))
print("Division:", calc.Division(num1, num2))
```

### Output

```text
Enter first number: 20
Enter second number: 4
Summation: 24.0
Subtraction: 16.0
Division: 5.0
```

### Result

Thus, the Python program demonstrating multiple inheritance for summation, subtraction, and division was written, executed, and verified successfully.
