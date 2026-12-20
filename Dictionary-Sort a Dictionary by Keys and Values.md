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
Add Code here
original_dict = {"banana": "yellow", "apple": "red", "cherry": "crimson"}

sorted_by_keys = dict(sorted(original_dict.items()))
sorted_by_values = dict(
    sorted(original_dict.items(), key=lambda item: item[1])
)

print("Original Dictionary:", original_dict)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
## Sample Output
<img width="367" height="252" alt="image" src="https://github.com/user-attachments/assets/265f0209-b4b1-4064-85cd-7e83a4c068b5" />

## Result
A Python program was written to define a dictionary and sort it alphabetically by keys using dict(sorted(original_dict.items())) and alphabetically by values using dict(sorted(original_dict.items(), key=lambda item: item[1])), displaying the original and both sorted dictionaries.
