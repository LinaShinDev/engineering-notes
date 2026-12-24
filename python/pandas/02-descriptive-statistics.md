# Reading describe() and working with durations

## df_bike.describe()

```python
print(df_bike.describe())
```

| Output | SQL | 메모 |
| --- | --- | --- |
| count | `COUNT(column)` | number of non-null values. 컬럼별로 null 제외 |
| mean | `AVG(column)` | 평균 |
| min | `MIN(column)` | 최솟값 |
| 25% | `PERCENTILE_CONT(0.25)` | 제1사분위수 |
| 50% | `PERCENTILE_CONT(0.5)` | 중앙값 |
| 75% | `PERCENTILE_CONT(0.75)` | 제3사분위수 |
| max | `MAX(column)` | 최댓값 |
| std | `STDDEV_SAMP(column)` | 표본 표준편차 |

## ms → min

```python
# Converted milliseconds to minutes
df_bike["Total duration(min)"] = df_bike["Total duration (ms)"].div(60000).round(2)
```

1분 = 60,000ms. 원래 컬럼은 그대로 두고 분 단위 컬럼을 추가함.

## IQR

75% 지점에서 25% 지점을 빼면 됨. 반올림 전 값으로 계산하려면 원래 ms 컬럼에서 시작.

```python
minutes = df_bike["Total duration (ms)"].div(60000)
iqr = minutes.quantile(0.75) - minutes.quantile(0.25)
```

In a mixed summary, a blank standard deviation for a timestamp can reflect an omitted statistic. Check missing timestamps separately with `df_bike["Start date"].isna().sum()`.

[Interpreting the results](../../statistics/descriptive-statistics.md)
