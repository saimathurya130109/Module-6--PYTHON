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
<img width="967" height="660" alt="image" src="https://github.com/user-attachments/assets/f997f346-ee8f-4635-beda-533e039c0137" />

## Output
<img width="385" height="210" alt="image" src="https://github.com/user-attachments/assets/28fbe805-096a-428c-bb95-f7debd2e77e4" />

## Result
The program defines the abstract base class Shape with the @abstractmethod calculate_area(), implements it in Rectangle (with default dimensions length=10, breadth=5, giving area 50) and Circle (with default radius=7, giving area 153.94), instantiates both subclasses, and prints their computed areas.
