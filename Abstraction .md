# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
import math
from abc import ABC ,abstractmethod
class shape:
    @abstractmethod
    def calculatearea(self):
        pass
class rectangle(shape):
    def __init__(self,l=5,b=3):
        self.l=l
        self.b=b
    def calculatearea(self):
        return self.l*self.b

class circle(shape):
    def __init__(self,r=5):
        self.r=r
    def calculatearea(self):
        return math.pi*self.r


r=rectangle()
c=circle()
print(r.calculatearea())
print(c.calculatearea())

        

        

```
## Output
<img width="178" height="37" alt="image" src="https://github.com/user-attachments/assets/46eea0c9-89fa-479e-8c96-dcf6c030dee6" />

## Result
Successfully created an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.
