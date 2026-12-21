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
Add Code Here
'''
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a

s = input("Enter a string: ")
print(remove(s))
'''
## Output
<img width="401" height="112" alt="Screenshot 2026-12-21 225258" src="https://github.com/user-attachments/assets/34633c7e-11f7-4e7d-82ef-8aa996d7e035" />

## Result

Thus, the Python program to remove the character at a given index from a string using a function was executed successfully.
