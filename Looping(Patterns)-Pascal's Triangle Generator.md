# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
rows = int(input("Enter the number of rows: "))

for i in range(rows):
    # Print leading spaces to shape the triangle
    for _ in range(rows - i - 1):
        print(" ", end=" ")

    # Compute and print each value in row i using C(i, k)
    value = 1
    for k in range(i + 1):
        print(f"{value:4}", end=" ")
        value = value * (i - k) // (k + 1)

    print()
    ```


## Sample Output
<img width="1852" height="142" alt="image" src="https://github.com/user-attachments/assets/e0c63f6d-1feb-490e-b25b-7ae8915d6753" />



## Result
The given program is executed
