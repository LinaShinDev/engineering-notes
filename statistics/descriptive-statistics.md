# What makes a bike ride typical?

London bike rentals averaged about 22 minutes. The median was 13.6 minutes. Why do these two measures differ?

## Mean, median, mode

- Mean (평균) → the average of all the values
- 50% (중앙값) → the middle value after sorting in ascending order. 개수가 짝수면 가운데 두 값의 평균.
- 최빈값 (mode) → the most frequent value

중앙값이 실제 평균값에 가까운 건가? 대여 시간이 10, 10, 10, 10, 100분이면 평균은 28분이고 중앙값과 최빈값은 둘 다 10분. 100분짜리 한 건이 평균을 많이 올림.

## 표준편차는 중앙값을 기준으로 보는 건가?

- Standard deviation → calculated based on the mean. 평균을 기준으로 데이터가 얼마나 퍼져 있는지 확인하는 것.
- IQR (Interquartile Range) → 75% 지점 − 25% 지점. 가운데 50%의 범위가 얼마나 넓은지 확인.
- MAD (Median Absolute Deviation) → 중앙값으로부터 얼마나 멀리 떨어져 있나 측정. 각 값과 중앙값 차이의 절댓값을 구하고 다시 중앙값을 구함. 극단적인 값의 영향을 적게 받음.

자전거 대여 시간은 25% 지점이 약 7.8분, 75% 지점이 약 22.6분. IQR은 약 14.8분.

The maximum recorded duration was about 45 days. Before excluding long rentals, check the start and end timestamps against the recorded duration and account for the timestamp precision.

[Calculating the summary in pandas](../python/pandas/02-descriptive-statistics.md)

## MAD도 단위가 min인가?

대여 시간이 분이면 중앙값도 분이고, 각 대여 시간에서 중앙값을 뺀 차이도 분. 절댓값을 구하고 다시 중앙값을 구해도 단위는 그대로 min.

- `(duration - median).abs()` → 각 기록이 중앙값에서 몇 분 떨어져 있는지.
- MAD → 위에서 구한 거리들의 중앙값.

예를 들어 절대편차가 [0, 2, 2, 4, 96]이면 가운데 값은 2. 마지막 값이 960으로 커져도 MAD는 2로 유지됨. 이런 걸 보고 robust to outliers라고 하는구나.

### Day 1 실습에서 6.79분은 뭘 의미하지?

[직접 작성한 코드](https://github.com/LinaShinDev/python_exercise_analysis/blob/5332ab4/visualization.py)에서 대여 시간의 중앙값은 13.64분, MAD는 6.79분으로 기록해 뒀다.

1. `duration - median` → 중앙값 하나를 모든 대여 시간에서 빼 줌 (broadcasting).
2. `np.abs(data_deviation)` → 짧든 길든 얼마나 떨어졌는지만 봄.
3. `np.median(absolute_deviation)` → 그 거리들의 중앙값을 구함.

The median ride lasted 13.64 minutes. At least half of the rides were within 6.79 minutes of that median.

## Q1과 Q3를 손으로 구하면 pandas와 항상 같을까?

**손계산하면서 적은 메모**

> median을 중심으로 왼쪽이 q1, 오른쪽이 q3가 되며 중앙 두개의 평균이 q1, q3 가 됨

**계산법을 비교할 때**

정렬한 데이터를 두 부분으로 나눠 각각의 중앙값을 구하는 방식에서는 각 부분의 개수가 짝수일 때 가운데 두 값의 평균을 쓴다. 전체 개수가 홀수라면 가운데 값을 양쪽에 포함하는지에 따라서도 답이 달라진다.

반면 pandas의 `quantile()`과 NumPy의 `percentile()`은 기본적으로 선형 보간을 쓴다. 값이 n개이고 첫 번째 위치를 0으로 세면, 비율 p에 해당하는 위치는 `(n - 1) × p`다. 위치가 정수면 그 값을 읽고, 두 위치 사이면 소수 부분만큼 다음 값 쪽으로 이동한다.

영화관 대기 시간 문제처럼 NumPy 기본 기준이 주어지면 손계산도 그 기준으로 맞춰 본다. Q1과 Q3가 달라지면 IQR과 아래 경계값도 달라질 수 있다.

## Outlier 후보에 들어가면 빼도 되나?

> lower fence -> q1 - (iqr * 1.5) upper fence q3 + (iqr * 1.5)

- Lower fence → Q1 − 1.5 × IQR
- Upper fence → Q3 + 1.5 × IQR

1.5배는 rule of thumb. 이 기준에서는 하한보다 작거나 상한보다 큰 값이 후보가 됨. 경계값과 같으면 포함하지 않으니까 `<`, `>`를 씀.

오래 빌린 건지 기록에 오류가 있는 건지 아직 모르는데 바로 지워도 되나? 일단 원본은 두고 [히스토그램에서 보여줄 범위만 조정함](histogram.md).
