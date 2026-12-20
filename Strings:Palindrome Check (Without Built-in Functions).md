# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
def is_palindrome(text):
    left, right = 0, len(text) - 1
    while left < right:
        if text[left] != text[right]:
            return False
        left += 1
        right -= 1
    return True
word = "google"
if is_palindrome(word):
    print(f'"{word}" is a palindrome')
else:
    print(f'"{word}" is not a palindrome')

## Output
<img width="492" height="270" alt="image" src="https://github.com/user-attachments/assets/d2cd15e8-b914-4031-8dd4-9527ab1730ff" />

## Result
The program was sucessfully executed
