# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
d = {'b': 3, 'a': 1, 'c': 2}

print("Original:", d)

print("Sorted by keys:", dict(sorted(d.items())))

print("Sorted by values:", dict(sorted(d.items(), key=lambda x: x[1])))
## Sample Output
<img width="427" height="226" alt="image" src="https://github.com/user-attachments/assets/25b52a3c-04b4-430f-a95f-dfac1adf490d" />

## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.
