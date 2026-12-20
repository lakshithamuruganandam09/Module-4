# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
Add code here
list1 = [10, 20, 30, 40]

try:
  print("Accessing element at index 5:", list1[5])
except IndexError:
  print("You're out of list range")
## Output
<img width="263" height="42" alt="image" src="https://github.com/user-attachments/assets/07fc66b0-b2fb-484a-9b86-5baa095fb5aa" />

## Result
A Python program was written with an integer list list1 and a try-except block that attempted to access out-of-range index 5 (list1[5]), caught the resulting IndexError, and printed "You're out of list range".
