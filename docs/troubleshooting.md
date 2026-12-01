---
title: Appendix - Troubleshooting & FAQ
nav_order: 10
---

# Troubleshooting & FAQ

Quick answers to the issues participants run into most often during this lab.

---

## "Object does not exist, or operation cannot be performed" errors

This is almost always a session context problem. Re-run the context check from [Environment Setup](environment_setup.md):

```sql
SELECT
    CURRENT_USER(),
    CURRENT_ROLE(),
    CURRENT_DATABASE(),
    CURRENT_WAREHOUSE();
```

- If `CURRENT_ROLE()` is not `DAS_SFK_IOP_TRAIN_APPLAB_USERS`, re-run the `USE ROLE` statement.
- If `CURRENT_DATABASE()` or `CURRENT_SCHEMA()` is blank or wrong, re-run the `USE DATABASE` / `USE SCHEMA` statements.
- Each new worksheet or notebook starts with a fresh session — context does **not** carry over between files.

---

## My query is "stuck" / spinning

This usually means the warehouse is starting back up after being auto-suspended. Wait a few seconds and the query should begin running. If it does not start within a minute, confirm `CURRENT_WAREHOUSE()` is set to `AD_HOC_WH_TRAIN`.

---

## "Table already exists" or I loaded data twice

Each participant's table is named with their own SOUID (`IRIS_<YOUR_SOUID>`, `CUSTOMER_ADDRESSES_<YOUR_SOUID>`), so you should never collide with another participant. If you re-run the Load Data wizard or `write_pandas` and the table already exists:

- The Load Data wizard will prompt you to append to or replace the existing table.
- `session.write_pandas(..., overwrite=True)` replaces the table automatically — this is expected in the Final App Lab.

---

## My column names in SQL don't match (`sepal_length` vs `SEPAL_LENGTH`)

Unquoted identifiers in Snowflake are case-insensitive and are folded to uppercase, so `sepal_length` and `SEPAL_LENGTH` refer to the same column. If you get a "column does not exist" error, double-check:

- You are querying the table you expect (correct database/schema).
- The column wasn't created with quoted, case-sensitive names. Run `DESC TABLE <table_name>;` or `SHOW COLUMNS IN TABLE <table_name>;` to see the exact column names.

---

## `pip install Faker` fails in the notebook

This means the notebook's package repository isn't configured yet. Revisit [Final App Lab – Step 3 (Update repositories)](final_app_lab.md) and confirm the `SNOWFLAKE.SNOWPARK.PYPI_SHARED_REPOSITORY` artifact repository is selected, then click **Save and Restart** before trying the install again.

---

## My notebook won't connect / "Create and connect" hangs

- Confirm you are connected to the State Network VPN.
- Try refreshing the page and clicking **Connect** again.
- If it still doesn't connect after a minute, flag it for your instructor — the compute pool backing notebooks may need to spin up.

---

## I lost track of which worksheet/notebook I was working in

- Use **Recently Viewed** on the Snowsight home page to jump back to recently opened worksheets and notebooks.
- Your files live under **Projects → Workspaces → My Workspace**.

---

Still stuck? Ask your instructor — don't spend more than a couple of minutes stuck on any one step during the live session.
