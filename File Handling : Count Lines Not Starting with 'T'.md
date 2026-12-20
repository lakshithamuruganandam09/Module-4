# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
Add code here
with open("story.txt", "r") as file:
  count = 0
  for line in file:
    if not line.startswith("T"):
      count += 1

print("Number of lines not starting with 'T':", count)
## Output
<img width="366" height="85" alt="image" src="https://github.com/user-attachments/assets/f5aceda7-4bbc-43bb-a2ed-68b9ed422e1d" />

## Result
A Python program was written to open story.txt in read mode ("r"), initialize count to 0, iterate through each line, increment count whenever a line does not start with 'T', and print the final count (2 for the sample file).
