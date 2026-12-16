# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
<img width="818" height="450" alt="image" src="https://github.com/user-attachments/assets/7436f9bc-e554-46da-8c5f-2d26179dccf3" />

## Output
<img width="472" height="152" alt="image" src="https://github.com/user-attachments/assets/26ca3f48-55b5-410c-972e-07730632c3c8" />

## Result
The program defines class A with __init__() to store self.a and __lt__() to overload the < operator, compares ob1 (a = 2) and ob2 (a = 3) via ob1 < ob2, and prints "ob1 is less than ob2".
