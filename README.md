# Loading CSV files into Snowflake

I wanted one script that could take a folder of CSV files and load them into Snowflake. These are the six versions I went through.

| File | What it does |
|---|---|
| `V1.py` | Loads into MySQL, adding to a table or replacing it |
| `V2.py`, `V3.py` | First Snowflake versions |
| `V4.py`, `V5.py` | Try other ways to build the table and handle blanks |
| `V6.py` | You choose the table, the stage, and whether to add or replace |

Start with `V6.py`.

```
pip install pandas snowflake-connector-python
```

Add your own Snowflake login before you run it, and don't commit it.
