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
~~~
import math
class Cse:
    def mech(self,a):
        area=math.pi*a*a
        print(f"Area of circle: {area:.2f}")
a=int(input())
obj=Cse()
obj.mech(a)
~~~

## Output

<img width="952" height="280" alt="image" src="https://github.com/user-attachments/assets/4e665822-777f-423e-b847-de1f1bd24110" />





## Result

Hence the program executed successfully!
