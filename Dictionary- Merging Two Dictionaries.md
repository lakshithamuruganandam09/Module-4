## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

Add code here
<img width="331" height="275" alt="image" src="https://github.com/user-attachments/assets/dc1a0f37-8967-4b96-b098-b54bd6195f73" />

## Output
<img width="345" height="70" alt="image" src="https://github.com/user-attachments/assets/4b9610db-91fc-4f48-a2be-2505b6d0fc05" />

## Result
A Python function merge() was defined using dictionary unpacking (**) to combine dict1 and dict2, where overlapping key 'b' took the value 20 from dict2 and all unique keys from both dictionaries were included in the result.
