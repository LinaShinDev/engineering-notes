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
