# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
<img width="783" height="662" alt="image" src="https://github.com/user-attachments/assets/e6957995-5991-44ef-8c0b-b379b4240a55" />

## Output
<img width="365" height="237" alt="image" src="https://github.com/user-attachments/assets/ab16f539-1772-4ea3-bc57-68d21b93356e" />

## Result
The program defines Beans (Vegetable, Green) and Mango (Fruit, Yellow) with identical type() and color() method names, passes both objects into the generic func(obj) function, and demonstrates polymorphism as each object executes its own implementation.
