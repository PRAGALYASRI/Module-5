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
class Student:
  def __init__(self):
    print("This is non-parameterized constructor")
    self.a = input("Enter student name: ")

  def show(self):
    print("Welcome,", self.a)


s1 = Student()
s1.show()

## Output
Enter student name: Ananya
This is non-parameterized constructor
Welcome, Ananya

## Result
The Python program successfully creates a Student class with a default (__init__) constructor, stores the student's name in instance variable self.a, and displays the welcome message using the show method.
