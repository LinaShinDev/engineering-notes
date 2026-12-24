# Inspecting a DataFrame

[main.py](https://github.com/LinaShinDev/python_exercise_analysis/blob/d4f8daf/main.py) · [data_loader.py](https://github.com/LinaShinDev/python_exercise_analysis/blob/d4f8daf/data_loader.py)

Some columns require a string format. 대여소 번호나 자전거 번호는 앞자리 0을 유지하려고 string으로 읽음.

```python
print(df_bike.columns)
print(df_bike.head())
print(df_bike.shape)  # (number of rows, number of columns)
df_bike.info()        # info() doesn't need print()
```

In the London bike rental data, each row represents a rental. A station can appear in many rows.

| Question | pandas | SQL equivalent |
| --- | --- | --- |
| How many rows and columns? | `df.shape` | `COUNT(*)` for rows, schema metadata for columns |
| What are the column names? | `df.columns` | `information_schema.columns` |
| Which values occur most often? | `df["Start station"].value_counts()` | Filter out NULLs, group by station and order by descending count |

처음에 `shape` 찍었을 때는 `(1665849, 11)`. 여기서 1,665,849는 대여 건수.
지금은 `data_loader.py`에서 `Total duration(min)`을 추가해서 컬럼이 11개 → 12개.

## Does the last row represent the earliest trip?

`head()` and `tail()` follow the current row order. To inspect the earliest trips, sort by the parsed start time first, just as SQL needs an explicit `ORDER BY` before `LIMIT`.

```python
df_bike.info()
print(df_bike.sort_values("Start date").head())
```

`print(df_bike.info())`로 찍으면 왜 마지막에 `None`이 나오지? `info()`가 직접 출력하고 반환하는 값이 `None`이라서.
