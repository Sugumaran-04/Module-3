# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
def remove_char(text, index):
    return text[:index] + text[index + 1:]
print(remove_char("hello", 1))  

## Output
<img width="451" height="262" alt="image" src="https://github.com/user-attachments/assets/111ed2a4-3d85-46af-9281-734bd051bdad" />

## Result
The result was sucess fully executed.
