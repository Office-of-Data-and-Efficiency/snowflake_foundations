---
title: Module 7 - Snowpark Notebooks
nav_order: 8
---

# Snowpark Notebooks in Snowsight

Snowflake Notebooks is a unified development interface in Snowsight that provides an interactive, cell-based programming environment for:

- Python  
- SQL  
- Markdown  

Within Notebooks, you can leverage Snowflake data to:

- Perform exploratory data analysis  
- Develop machine learning models  
- Execute data engineering workflows  
- Document your work alongside code  

All within the same interface.


## What This Will Demonstrate

- Switching between SQL and Python cells  
- Executing SQL natively inside a Notebook  
- Executing SQL from within Python using Snowpark  
- Unified development experience inside Snowsight  

---

## Step 1 – Open a Snowpark Notebook

1. Hover over **Projects** in the navigation menu.  
2. Click **Workspaces**.
3. Click **+ Add New**
4. Click **Notebook**
5. Name the file `IRIS_<YOUR_SOUID>_NOTEBOOK.ipynb`

## Step 2 – Start the Notebook Session
1. Click **Connect**
2. Leave the service name as is and click **Create and connect**

## Step 3 - Set the context for the notebook
1. In Cell 1 in `Add Name...` type **Set Session Context**
2. Change the type of cell from **PY** to **SQL** and type the following:
   ```sql
   USE ROLE DAS_SFK_IOP_TRAIN_APPLAB_USERS;
   USE DATABASE IOP_APP_LAB_DB;
   USE SCHEMA IRIS;
   USE WAREHOUSE AD_HOC_WH_TRAIN;
   ```
3. Click the ▶ button to execute the cell.

---

## Step 4 – Add Python cell

1. Click **+ Python** to add a new cell
2. In `Add Name...` type **Get Session Context**
3. Modify **Cell 2** to the following:

   ```python
   from snowflake.snowpark.context import get_active_session
   session = get_active_session()
   print("User:", session.get_current_user())
   print("Role:", session.get_current_role())
   print("Database:", session.get_current_database())
   print("Schema:", session.get_current_schema())
   ```

Click the ▶ button to execute the cell.

You should see output confirming your UserID, active role, database, and schema.

### Why This Matters

The `get_active_session()` function gives us access to the notebook's current Snowflake session context because if something fails due to permissions, checking these values should be the first step in debugging the issue.

---

## Step 5 - Add SQL cell
1. Click `+ SQL` to add a new SQL cell.
2. In `Add Name...` type **sql_example**
3. Add the following SQL statement:

   ```sql
   SELECT *
   FROM IRIS_<YOUR_SOUID>
   WHERE SEPAL_LENGTH > 6
   AND PETAL_WIDTH BETWEEN 1.5 AND 2.5
   ORDER BY SEPAL_LENGTH DESC
   LIMIT 5;
   ```

Run the cell ▶ and observe the filtered results.

---

## Step 6 – Add Python cell

1. Click **+ Python** to add a new cell.  
2. In `Add Name...` type **python_example**
3. Add the following python script to the cell:

```python
df = session.sql("""
    SELECT *
    FROM IRIS_<YOUR_SOUID>
    WHERE PETAL_LENGTH > 1.4
    ORDER BY PETAL_LENGTH DESC
    LIMIT 5
""")

df.show()
```

Run the cell ▶

### What This Code Does

We create a DataFrame by running a SQL query:

- `SELECT *` → Select all columns  
- `FROM IRIS_<YOUR_SOUID>` → Use the Iris dataset table  
- `WHERE PETAL_LENGTH > 1.4` → Filter rows based on a condition  
- `ORDER BY PETAL_LENGTH DESC` → Sort from largest to smallest  
- `LIMIT 5` → Return only 5 rows  

The result of the SQL query is stored in a Snowpark DataFrame called `df`.

---

### Why This Is Powerful

Snowpark allows us to:

- Write familiar SQL
- Execute it inside Snowflake
- Work with the results as a Python DataFrame
- Continue transforming data using Python if needed

---

### Final Step

`df.show()` displays the results directly in the notebook so we can inspect the data.

### Observations:

- SQL is executed inside Python  
- Snowpark returns results as a DataFrame  
- Output is displayed directly in the notebook  

---

**Next:** [Module 8 - Final App Lab →](final_app_lab.md)

