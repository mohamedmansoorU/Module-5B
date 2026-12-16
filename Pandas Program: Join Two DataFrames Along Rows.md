# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Dhanush', 'Karthik', 'Arun', 'Manoj'],
    'marks': [200, 210, 190, 220]
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Ravi', 'Kumar', 'Priya', 'Divya'],
    'marks': [180, 195, 205, 215]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print(result)
## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6d8abfc7-c798-43a1-8c37-e0ced314a32d" />

## Result
Thus, the Python program to join two Pandas DataFrames along rows using pd.concat() with axis=0 was executed successfully.
