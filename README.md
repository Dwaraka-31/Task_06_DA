# Task 6: Sales Summary from SQLite Database  

## 📌 Task Overview  
In this task, we worked with a **SQLite database** (`sales_data.db`) containing product sales records.  
The objective was to:  
- Query sales data using **SQL inside Python**  
- Summarize results (total quantity and total revenue per product)  
- Visualize the summary using a **bar chart**  

This task demonstrates the integration of **SQL + Python + Pandas + Matplotlib** for simple data analysis.  

## 🛠 Tools & Technologies Used  
- **Python 3.x** (programming language)  
- **SQLite (sqlite3)** → for database connection  
- **Pandas** → for handling SQL query results  
- **Matplotlib** → for plotting bar charts  
- **Jupyter Notebook** → for running code step by step  

## 🔄 Workflow  
The steps followed in the Jupyter Notebook (`sales_summary.ipynb`):  

1. **Import Libraries**  
   Loaded `sqlite3`, `pandas`, and `matplotlib`.  

2. **Connect to Database**  
   Established connection with `sales_data.db`.  

3. **SQL Query**  
   Executed query to calculate total sales quantity and total revenue by product.  

4. **Load into Pandas**  
   Retrieved SQL query results into a Pandas DataFrame.  

5. **Display Results**  
   Printed the sales summary table inside the notebook.  

6. **Visualization**  
   Created a **bar chart** for revenue by product using Matplotlib.  

7. **Save Outputs**  
   Exported the chart as `sales_chart.png`.  

8. **Close Connection**  
   Disconnected from the database.  


## 📂 Deliverables  
- **sales_data.db** → SQLite database file  
- **sales_summary.ipynb** → Jupyter Notebook with code  
- **sales_chart.png** → Output bar chart image  
- **README.md** → Documentation file  

---

## 📊 Results  

### ✅ Sales Summary Table (Example Output)

  product   total_qty   revenue
0 Headset     12          385.0
1 Keyboard    14          660.0
2 Laptop       8         5750.0
3 Monitor      6          920.0
4 Mouse       25          470.0


### ✅ Sales Chart  
- A **bar chart** (`sales_chart.png`) was generated showing **Revenue by Product**.  


## 🎯 Learnings from Task 6  
By completing this task, we learned how to:  
- Connect Python to a SQLite database  
- Write and run **SQL queries** inside Python  
- Use Pandas to fetch and manipulate query results  
- Perform **basic data summarization** (totals, group by)  
- Visualize SQL query results using **Matplotlib**  
- Save analysis outputs (tables, charts) for reporting  

