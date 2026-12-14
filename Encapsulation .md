# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```
class rectangle:
    def __init__(self,length,breadth):
        self.__length=length
        self.__breadth=breadth
        print(self.__length)
        print(self.__breadth)
r=rectangle(5,3)
        
```
## Output
<img width="40" height="45" alt="image" src="https://github.com/user-attachments/assets/c784b1d4-26ff-44e5-ad3a-c53d0b888805" />

## Result
Successfully implemented **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.
