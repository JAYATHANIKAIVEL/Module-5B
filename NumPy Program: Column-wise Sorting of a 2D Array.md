# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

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

sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Array sorted column-wise:")
print(sorted_arr)
```

## Output

<img width="559" height="404" alt="image" src="https://github.com/user-attachments/assets/a20b8292-290a-4a53-a3ee-63b2ce79f898" />


## Result
Successfully wrote a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.
