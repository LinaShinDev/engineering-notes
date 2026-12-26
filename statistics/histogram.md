# Histogram으로 대여 시간 보기

SQL로 생각하면 대여 시간을 구간별로 나눠서 GROUP BY 하고 COUNT(*) 찍는 거랑 비슷함.

| Histogram | SQL로 생각해 보면 |
| --- | --- |
| Binning (구간화) | CASE WHEN 등으로 각 대여 시간이 어느 구간에 속하는지 정함 |
| Bin (구간) | GROUP BY 할 기준. 예를 들면 5분 이상 10분 미만 |
| Bin width | 구간의 너비. 위 예시에서는 5분 |
| Frequency (빈도) | 구간별 COUNT(*). 이번 그래프의 y축 |

## 딱 10분이면 어디에 들어가지?

Matplotlib에서 구간이 [5, 10), [10, 15), [15, 20]이면 10분은 두 번째 구간에 들어감. 반개구간(half-open interval)을 쓰고 마지막 구간만 오른쪽 끝값도 포함함.

`bins=10`이면 구간은 10개, 경계값은 11개. 이번 [자전거 실습](https://github.com/LinaShinDev/python_exercise_analysis/blob/5332ab4/visualization.py)에서는 20개 구간으로 나눔.

## 그럼 이상치 후보는 어디 갔지?

`range=(max(0, lower), upper)`로 지정함. SQL의 WHERE처럼 이 범위 안의 값만 이번 히스토그램에 집계됨. 원본 데이터는 그대로 남아 있음. [IQR 경계](descriptive-statistics.md)와 정확히 같은 값은 그래프에 포함됨. 단, 하한이 음수라면 그래프는 0분부터 시작함.

- Modal bin (최빈 구간) → 이번처럼 구간 너비가 같고 빈도를 표시하면 가장 높은 막대. 정확히 몇 분이 최빈값인지는 막대만 보고 알 수 없음.
- Right-skewed distribution (우측 꼬리가 긴 분포) → 큰 값 쪽으로 꼬리가 길게 이어짐. 표시 범위를 줄이면 긴 대여 기록이 안 보이니까 전체 분포를 해석할 때 주의하기.

## Day 1 — 평균선은 왜 중앙값보다 오른쪽에 있지?

`plt.axvline()`으로 평균은 빨간 점선, 중앙값은 초록 점선으로 표시했다. 긴 대여 기록 몇 건이 평균을 끌어올릴 수 있음. 중앙값은 정렬했을 때 가운데 위치를 보니까 극단적으로 긴 기록의 영향을 덜 받는다.

A few very long rides can pull the mean upwards.

그런데 히스토그램에서 긴 대여 시간을 잘라서 보여주면 평균도 바뀌나?

- 막대 → `plt.hist()`의 range 안에 있는 대여 기록만 집계.
- 세로선 → `np.mean(duration)`, `np.median(duration)`에 전체 대여 시간을 넘겼으니 표시 범위를 바꿔도 그대로.

SQL로 보면 막대를 그리는 집계에만 WHERE를 걸고 평균과 중앙값은 전체 테이블에서 따로 구한 셈이다. 실습 코드의 범례에 적은 ‘IQR data’는 오해의 여지가 있다. 지금 계산 기준은 ‘All rides’다.

[중앙값에서 보통 얼마나 떨어져 있을까?](descriptive-statistics.md)
