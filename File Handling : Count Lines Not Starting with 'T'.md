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
import io

data = """The sun is bright.
A boy is playing.
This is Python.
Hello world."""

count = 0

f = io.StringIO(data)

for line in f:
    if not line.startswith('T'):
        count += 1

print("Count:", count)

## Output
<img width="371" height="222" alt="image" src="https://github.com/user-attachments/assets/d25f4857-ad3d-4d94-bc27-3ff8ceb3d7d2" />


## Result
Thus, the Python program to count the number of lines that do not start with 'T' in a text file was executed successfully
