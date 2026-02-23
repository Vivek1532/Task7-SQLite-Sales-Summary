# 🎤 Data Analyst Internship – Task 7  
## Interview Questions & Answers

---

## 📌 1. How did you connect Python to a database?

I used the built-in sqlite3 library in Python.

```python
import sqlite3
conn = sqlite3.connect("sales_data.db")
```

This connects Python to the SQLite database file.

If the file does not exist, it is automatically created.

---

## 📌 2. What SQL query did you run?

I ran a GROUP BY query to calculate total quantity and total revenue per product.

```sql
SELECT 
    product,
    SUM(quantity) AS total_quantity,
    SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product;
```

---

## 📌 3. What does GROUP BY do?

GROUP BY groups rows that have the same value in a specified column.

Example:

If there are multiple rows for "Laptop",  
GROUP BY combines them and performs aggregation like SUM.

---

## 📌 4. How did you calculate revenue?

Revenue was calculated using:

```sql
SUM(quantity * price)
```

Formula:

Revenue = Quantity × Price

---

## 📌 5. How did you visualize the result?

I used matplotlib to create a bar chart:

```python
df.plot(kind='bar', x='product', y='total_revenue')
```

This shows revenue comparison across products.

---

## 📌 6. What does pandas do in your code?

Pandas:

• Loads SQL query result into DataFrame  
• Makes data easier to analyze  
• Simplifies plotting  

Example:

```python
df = pd.read_sql_query(query, conn)
```

---

## 📌 7. What’s the benefit of using SQL inside Python?

Benefits:

• Combines database querying with Python analysis  
• Automates data workflows  
• Useful in real-world analytics projects  
• Handles structured data efficiently  

---

## 📌 8. Could you run the same SQL query directly in DB Browser for SQLite?

Yes.

The same SQL query can be executed directly inside:

• DB Browser for SQLite  
• SQLite command line  
• Any database interface  

The logic remains the same.

---

## 📌 9. Explain the Data Flow Diagram

```
SQLite Database
      ↓
SQL Query (GROUP BY + SUM)
      ↓
Pandas DataFrame
      ↓
Print Output
      ↓
Matplotlib Bar Chart
```

---

## 📌 10. What type of analysis is this?

This is:

• Basic Sales Analysis  
• Aggregation Analysis  
• Revenue Summary Reporting  

