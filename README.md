# 📊 Data Analyst Internship – Task 7  
## Basic Sales Summary using SQLite & Python

---

## 🎯 Objective

The objective of this task was to:

• Use SQL inside Python  
• Create a small SQLite database  
• Extract sales summary using SQL queries  
• Display results using print statements  
• Visualize revenue using a simple bar chart  

---

## 🛠 Tools & Technologies Used

• Python  
• SQLite (sqlite3 – built into Python)  
• Pandas  
• Matplotlib  
• VS Code  

---

## 📂 Project Workflow

```
Python Script
     ↓
Connect to SQLite Database
     ↓
Create Sales Table
     ↓
Insert Sample Data
     ↓
Run SQL Query (GROUP BY)
     ↓
Load Results into Pandas
     ↓
Print Output
     ↓
Generate Bar Chart
```

---

## 🗄 Database Creation

The SQLite database `sales_data.db` was created using:

```python
conn = sqlite3.connect("sales_data.db")
```

If the database file does not exist, Python automatically creates it.

---

## 🏗 Table Structure

A table named `sales` was created with the following schema:

```sql
CREATE TABLE IF NOT EXISTS sales (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    product TEXT,
    quantity INTEGER,
    price REAL
);
```

### Columns Explanation:

• id → Unique identifier  
• product → Product name  
• quantity → Number of units sold  
• price → Price per unit  

---

## 🧾 Sample Data Inserted

```python
sales_data = [
    ("Laptop", 5, 50000),
    ("Mouse", 10, 500),
    ("Keyboard", 7, 1500),
    ("Laptop", 3, 52000),
    ("Mouse", 5, 550)
]
```

---

## 🔎 SQL Query Used

```sql
SELECT 
    product,
    SUM(quantity) AS total_quantity,
    SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product;
```

### What This Query Does:

• Groups data by product  
• Calculates total quantity sold  
• Calculates total revenue  
• Uses aggregation functions (SUM)  

---

## 📊 Output Display

The results were loaded into pandas using:

```python
df = pd.read_sql_query(query, conn)
print(df)
```

Example Output:

| Product  | Total Quantity | Total Revenue |
|----------|---------------|--------------|
| Laptop   | 8             | 406000       |
| Mouse    | 15            | 7750         |
| Keyboard | 7             | 10500        |

---

## 📈 Visualization

Revenue was visualized using a bar chart:

```python
df.plot(kind='bar', x='product', y='total_revenue')
plt.savefig("sales_chart.png")
```

The chart shows revenue comparison across products.

---

## 🧠 Key Concepts Learned

• Connecting Python to SQLite database  
• Creating tables using SQL  
• Inserting records into database  
• Using GROUP BY with aggregation  
• Calculating revenue inside SQL  
• Importing SQL results into pandas  
• Visualizing results using matplotlib  

---

## 🎓 Learning Outcome

After completing this task, I can:

• Write SQL queries inside Python  
• Perform basic sales analysis  
• Use GROUP BY effectively  
• Create simple revenue visualizations  
• Build a mini end-to-end data pipeline  

---

## 📁 Files Included

• task7_sales_summary.py  
• sales_data.db  
• sales_chart.png  
• README.md  
• Interview_QA_Task7.md  

---
## 🚀 Author
Vivek Kumar

Beginner Data Analyst / Python Learner