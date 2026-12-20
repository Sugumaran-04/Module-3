# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
import re
def filter_no_e(items):
    pattern = re.compile(r"^[^e]*$")
    return [item for item in items if pattern.match(item)]
words = ["apple", "sky", "banana", "dry", "tree", "gym", "hello", "python"]
print(filter_no_e(words))  # ['sky', 'banana', 'dry', 'gym', 'python']
## Output
<img width="632" height="396" alt="image" src="https://github.com/user-attachments/assets/8c168565-67d3-4ad6-8a9a-a5821bd41979" />

## Result
The program was sucessfully executed.
