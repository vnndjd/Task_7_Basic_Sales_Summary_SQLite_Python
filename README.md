Task 7: Basic Sales Summary Using SQLite and Python

Objective
Use SQL inside Python to extract and summarize sales information from a SQLite database, including total quantity sold and revenue by product category.

Dataset
The project uses a supermarket sales dataset containing fields such as invoice ID, date, customer type, gender, product category, unit price, quantity, total sales, and payment method.

Tools Used
- Python
- SQLite
- sqlite3
- Pandas
- Matplotlib
- Google Colab

Analysis Performed
- Connected Python to a SQLite database
- Created a `sales` table
- Used SQL `GROUP BY` and `SUM()` functions
- Calculated total quantity sold
- Calculated revenue using Unit Price × Quantity
- Displayed SQL results using Pandas
- Created a bar chart showing revenue by product category

Key Findings
- Vegetables generated the highest revenue at 5,170.15.
- Dairy had the highest quantity sold with 178 units.
- A total of 836 units were sold.
- Overall calculated revenue was 23,383.21.

Conclusion
SQLite and Python provided a simple way to store, query, summarize, and visualize sales data. SQL was used for aggregation, while Pandas and Matplotlib were used to display and visualize the results.
