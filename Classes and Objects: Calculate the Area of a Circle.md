# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

Add code here
import math


class cse:

  def mech(self, r):
    area = math.pi * (r**2)
    return area


r = float(input("Enter the radius of the circle: "))
obj = cse()
area = obj.mech(r)
print(f"Area of the circle: {area:.2f}")
## Output
<img width="326" height="80" alt="image" src="https://github.com/user-attachments/assets/48092337-71d0-43a8-ae20-6931024dd45e" />

## Result
A Python class named cse with method mech was defined to calculate the area of a circle ($\pi r^2$), and an instance obj was created to compute and display 78.54 for a radius of 5.
