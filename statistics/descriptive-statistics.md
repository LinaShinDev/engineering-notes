# What makes a bike ride typical?

London bike rentals averaged about 22 minutes. The median was 13.6 minutes. Why do these two measures differ?

## Mean and median

The mean divides total rental time by the number of recorded durations. A single long rental can pull it upward. The median is the midpoint of the ordered observations. Half of the recorded durations were at or below about 13.6 minutes.

For a small example, the durations 10, 10, 10, 10 and 100 minutes have a mean of 28 and a median of 10. The mode, the most frequent value, is also 10.

## Spread

- Sample standard deviation measures spread around the mean. Squaring deviations gives distant values more weight.
- The interquartile range spans the middle half of observations. The first and third quartiles were about 7.8 and 22.6 minutes, giving an IQR of about 14.8 minutes.
- Median absolute deviation (MAD) is the median of the absolute distances from the median.

The maximum recorded duration was about 45 days. Before excluding long rentals, check the start and end timestamps against the recorded duration and account for the timestamp precision.

[Calculating the summary in pandas](../python/pandas/02-descriptive-statistics.md)
