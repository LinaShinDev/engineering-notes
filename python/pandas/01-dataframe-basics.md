# Inspecting a DataFrame

In the London bike rental data, each row represents a rental. A station can appear in many rows.

| Question | pandas | SQL equivalent |
| --- | --- | --- |
| How many rows and columns? | `df.shape` | `COUNT(*)` for rows, schema metadata for columns |
| What are the column names? | `df.columns` | `information_schema.columns` |
| Which values occur most often? | `df["Start station"].value_counts()` | Filter out NULLs, group by station and order by descending count |

`df_bike.shape` returned `(1665849, 11)`. That counts rentals, not distinct riders.

## Does the last row represent the earliest trip?

`head()` and `tail()` follow the current row order. To inspect the earliest trips, sort by the parsed start time first, just as SQL needs an explicit `ORDER BY` before `LIMIT`.

```python
df_bike.info()
print(df_bike.sort_values("Start date").head())
```

Call `info()` directly. It prints the summary and returns `None`, which explains the extra line when wrapped in `print()`.
