# Reading describe() and working with durations

The rental duration column uses milliseconds. Convert it to minutes before reading the summary, keeping the original values for later checks.

```python
minutes = df_bike["Total duration (ms)"].div(60_000)
print(minutes.describe().round(2))
```

| Output | SQL equivalent |
| --- | --- |
| count | COUNT(duration_ms) excludes nulls |
| mean, min, max | AVG, MIN, MAX |
| 25%, 50%, 75% | PERCENTILE_CONT at 0.25, 0.50 and 0.75 |
| std | STDDEV_SAMP |

Compute the interquartile range on the duration column alone. Printing two quartiles leaves the subtraction undone.

```python
iqr = minutes.quantile(0.75) - minutes.quantile(0.25)
```

In a mixed summary, a blank standard deviation for a timestamp can reflect an omitted statistic. Check missing timestamps separately with `df_bike["Start date"].isna().sum()`.

[Interpreting the results](../../statistics/descriptive-statistics.md)
