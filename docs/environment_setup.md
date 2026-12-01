---
title: Module 3 - Environment Setup
nav_order: 4
---

# Environment Setup

Before loading data or running queries, we need to confirm our session context.

Snowflake operations are controlled by:

- Role
- Warehouse
- Database
- Schema

If these are not set correctly, queries may fail.

The quickest way to set up our session context is to open a new SQL file.

In the top left corner of the navigation pane click `Projects` and then click `Workspaces`.

Under **My Workspace** click `+ Add New` and select `SQL File`.

This will create a new file called **Untitled.sql**.  The file name should be highlighted.  Let's give it a new name
`IRIS.sql`

---

## Option A - Set Context Using User Interface

### Set Context Using the UI

<table>
  <tr>
    <td align="center">
      <strong>Change Role & Warehouse</strong><br><br>
      <img src="assets/change_role_warehouse.png" width="400">
    </td>
    <td align="center">
      <strong>Change Database & Schema</strong><br><br>
      <img src="assets/change_database_schema.png" width="400">
    </td>
  </tr>
</table>

---
## Option B – Set Context Using SQL

Copy and paste the following SQL statement in the SQL file and click the ▶️ button.

```sql
USE ROLE DAS_SFK_IOP_TRAIN_APPLAB_USERS;
USE DATABASE IOP_APP_LAB_DB;
USE WAREHOUSE AD_HOC_WH_TRAIN;
```
Confirm your context by copying and pasting the following SQL statement under the previous SQL and click the ▶️ button again.
```sql
SELECT
    CURRENT_USER(),
    CURRENT_ROLE(),
    CURRENT_DATABASE(),
    CURRENT_WAREHOUSE();
```

---

**Next:** [Module 4 - Workspaces →](workspaces.md)