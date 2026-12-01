---
title: Module 8 - Final App Lab
nav_order: 9
---

# Snowflake Foundations – Final App Lab

## Synthetic Data + Snowpark + SQL 

---

## Lab Overview

In this final hands-on lab, participants will:

1. Generate synthetic customer data using Faker
2. Write data to Snowflake using Snowpark
3. Dynamically create a personalized table using their SOUID
4. Query and analyze the data using SQL

---

# Part 1 – Creating Snowpark Notebook and installing Faker package

## Step 1: Create a Snowpark Notebook

1. Hover over **Projects** in the navigation menu.  
2. Click **Workspaces**.
3. Click **+ Add New**
4. Click **Notebook**
5. Name the file `FAKER_<YOUR_SOUID>_NOTEBOOK.ipynb`

## Step 2 – Start the Notebook Session
1. Click **Connect**

2. Leave the service name as is and click **Create and connect**

## Step 3 - Update repositories
1. Once connected click on the dropdown arrow beside **Connected** 
    <br/><img src= "assets/connected_drop_down.png" width ="100">
2. Hover over the **Connected service** name and click on the pencil icon to edit the connection
    <br/><img src= "assets/add_library.png" width ="400">
3. Under **Artifact repositories** click the drop down and choose `SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY`
4. Click **Save and Restart**

## Step 4 - Install Faker
1. In cell 1 which should be Python type the following 
    ``` python
    pip install Faker
    ```
2. Click the ▶ button to execute the cell.
3. Once the package is downloaded a message like below should appear
    ```
    Looking in indexes: https://1wtauthtoken:****@ohiodw-dasioptrain1.registry-local.snowflakecomputing.com/artifactRepository/v1/python/_/snowflake/snowpark/pypi_shared_repository/simple
    Collecting Faker
    Downloading faker-40.63.0-py3-none-any.whl (2.1 MB)
        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.1/2.1 MB 407.1 MB/s  0:00:00
    Installing collected packages: Faker
    Successfully installed Faker-40.63.0
    Note: you may need to restart the kernel to use updated packages.
    ```


---
# Part 2 - Create Snowpark Notebook and Create Synthetic Data with Faker
## Step 1: Set Snowpark Session Context

1. Delete `pip install Faker` and Enter the following Python code into cell 1, rename cell 1 `Session_Context`, and click ▶.

    ```python
    from snowflake.snowpark.context import get_active_session
    session = get_active_session()

    # Set Context
    session.use_database("IOP_APP_LAB_DB")
    session.use_schema("FAKER")
    session.use_role("DAS_SFK_IOP_TRAIN_APPLAB_USERS")

    # Review our context. This is a good habit!
    print("User:", session.get_current_user())
    print("Role:", session.get_current_role())
    print("Database:", session.get_current_database())
    print("Schema:", session.get_current_schema())
    ```

2. Confirming your session context is a best practice.  In real-world environments, writing to the wrong database or schema can have serious consequences.

---

## Step 2 – Defining Variables

Enter the following Python code into cell 2, rename cell 2 `Table_Variables`, and click ▶.

```python
# Entering these variables now will save time when creating the table
# and inserting the data in the following steps.
# This also ensures that all app lab users follow the same naming convention.

SOUID = "ABC123"  # <-- Replace with your SOUID

TABLE_NAME = f"CUSTOMER_ADDRESSES_{SOUID.upper()}"

print("Table will be created as:", TABLE_NAME)
```

Each participant will now generate their own uniquely named table.


## Step 3: 
### Visit <a href="https://faker.readthedocs.io/en/master/index.html" target="_blank">Faker Documentation</a> for more info.


This link is an excellent resource for learning how to use Faker to create synthetic data for testing and experimentation.

Enter the following Python code into cell 3, rename cell 3 `Synthetic_Data`, and click ▶.

```python
from faker import Faker
import pandas as pd
import random

fake = Faker()
Faker.seed(42)
random.seed(42)

def maybe_null(value, null_probability=0.2):
    return value if random.random() > null_probability else None

rows = []

for i in range(1, 201):
    rows.append({
        "customer_id": i,
        "first_name": fake.first_name(),
        "last_name": fake.last_name(),
        "address_line1": maybe_null(fake.street_address(), 0.10),
        "address_line2": maybe_null(fake.secondary_address(), 0.60),
        "city": maybe_null(fake.city(), 0.10),
        "state": maybe_null(fake.state_abbr(), 0.10),
        "zip_code": maybe_null(fake.zipcode(), 0.15),
        "country": maybe_null("USA", 0.02),
        "email": maybe_null(fake.email(), 0.20),
        "phone": maybe_null(fake.phone_number(), 0.25)
    })

df = pd.DataFrame(rows)

df.head()
```

This step intentionally introduces null values to simulate real-world data quality challenges.

You now have a synthetic dataset stored in a pandas DataFrame.

---

# Part 3 – Writing Data to Snowflake

## Step 4: Write Data to a New Snowflake Table

Click **+ Python** at the end of the `Synthetic_Data` cell and insert the following Python code. Rename this cell `WriteToSnowflake` and click ▶.

```python
# Because we set our session context in Step 1,
# we can continue to use this session to write the pandas DataFrame into Snowflake.

session.write_pandas(
    df,  # This is the synthetic data created in Step 3
    table_name=TABLE_NAME,  # This table name was defined in Step 2
    auto_create_table=True,  # Creates the table if it doesn't exist
    overwrite=True  # Overwrites the table if it already exists
)

print(f"Table {TABLE_NAME} created successfully.")  # This should match what we printed in Step 2
```

At this point, your synthetic dataset now exists inside Snowflake.

You have just moved data from Python into a cloud-native data platform using Snowpark.

---

# Part 4 – Validation

## Step 5: Switch to a SQL Cell and Preview Your Data

Click **+ SQL** at the end of the `WriteToSnowflake` cell and insert the following SQL. Click ▶ to confirm there are 200 records.

```sql
SELECT COUNT(*)
FROM CUSTOMER_ADDRESSES_ABC123; -- Replace ABC123 with your SOUID
```

You should see a result of:

```
200
```

This confirms your data was successfully written to Snowflake.

---

## Optional – Clean Up Your Lab Objects

To keep the shared `IOP_APP_LAB_DB` database tidy for future classes, you can drop the objects you created during this lab. This step is optional — check with your instructor if your tables should be kept for reference.

Run the following in a SQL cell or worksheet, replacing `<YOUR_SOUID>` with your SOUID:

```sql
USE ROLE DAS_SFK_IOP_TRAIN_APPLAB_USERS;
USE DATABASE IOP_APP_LAB_DB;

USE SCHEMA IRIS;
DROP TABLE IF EXISTS IRIS_<YOUR_SOUID>;

USE SCHEMA FAKER;
DROP TABLE IF EXISTS CUSTOMER_ADDRESSES_<YOUR_SOUID>;
```

> You can also delete the notebooks you created (`IRIS_<YOUR_SOUID>_NOTEBOOK` and `FAKER_<YOUR_SOUID>_NOTEBOOK`) from **Projects → Workspaces** if you no longer need them.

---


## What Did We Just Accomplish?

Let’s step back and look at what this lab demonstrated.

Conceptually, you completed an end-to-end data workflow:

- Created a Snowpark notebook environment
- Verified execution context (user, role, database, schema)
- Parameterized your workflow using variables
- Generated realistic synthetic customer data
- Simulated imperfect, real-world null patterns
- Used Snowpark to push a pandas DataFrame directly into Snowflake
- Automatically created a relational table
- Queried and validated the dataset using SQL

---

**Next:** [Troubleshooting & FAQ →](troubleshooting.md)
