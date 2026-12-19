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
class Details:
  def __init__(self):
    self.name = ""
    self.age = 0

  def getName(self):
    return self.name

  def getAge(self):
    return self.age


class Employee(Details):
  def __init__(self):
    super().__init__()
    self.employee_id = ""
    self.department = ""

  def getEmployeeDetails(self):
    self.name = input("Enter employee name: ")
    self.age = int(input("Enter employee age: "))
    self.employee_id = input("Enter employee ID: ")
    self.department = input("Enter department: ")

  def displayEmployee(self):
    print("\n--- Employee Details ---")
    print("Name:", self.getName())
    print("Age:", self.getAge())
    print("Employee ID:", self.employee_id)
    print("Department:", self.department)


class Patient(Details):
  def __init__(self):
    super().__init__()
    self.patient_id = ""
    self.disease = ""

  def getPatientDetails(self):
    self.name = input("\nEnter patient name: ")
    self.age = int(input("Enter patient age: "))
    self.patient_id = input("Enter patient ID: ")
    self.disease = input("Enter disease: ")

  def displayPatient(self):
    print("\n--- Patient Details ---")
    print("Name:", self.getName())
    print("Age:", self.getAge())
    print("Patient ID:", self.patient_id)
    print("Disease:", self.disease)


emp = Employee()
emp.getEmployeeDetails()

pat = Patient()
pat.getPatientDetails()

emp.displayEmployee()
pat.displayPatient()

## Sample Output
Enter employee name: Karthik
Enter employee age: 28
Enter employee ID: E102
Enter department: IT

Enter patient name: Meena
Enter patient age: 45
Enter patient ID: P205
Disease: Fever

--- Employee Details ---
Name: Karthik
Age: 28
Employee ID: E102
Department: IT

--- Patient Details ---
Name: Meena
Age: 45
Patient ID: P205
Disease: Fever
