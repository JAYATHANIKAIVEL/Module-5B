# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements row by row:")
data = []
for i in range(rows):
    row = list(map(int, input().split()))
    data.append(row)

arr = np.array(data)

print(f"Enter the new column ({rows} values):")
new_col = np.array(list(map(int, input().split())))

# Delete the second column (index 1)
deleted = np.delete(arr, 1, axis=1)

# Insert the new column at index 1
result = np.insert(deleted, 1, new_col, axis=1)

print("Original array:")
print(arr)
print("Array after replacing the second column:")
print(result)
```


## Output

<img width="766" height="430" alt="image" src="https://github.com/user-attachments/assets/0330eab8-f82d-4cb8-a828-af9e0c18eb86" />


## Result
Successfully wrote a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.
