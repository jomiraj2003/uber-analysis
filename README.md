# Uber Ride Request Analysis

Bridging the supply-demand gap with Python exploratory data analysis (pandas + matplotlib).

---

## 1. Project Overview

This project analyzes Uber ride-request data to find out **where and when riders fail to get a car**. A request fails when the driver cancels it or when no car is available. Each failed request is lost revenue and a rider who may switch to another app. The analysis shows that failures are not random: they cluster at predictable times and places, and the cause is different at each place.

**Business question:** *Where and when is the supply-demand gap (Cancelled / No Cars Available) the worst, so Uber can rebalance driver allocation?*

### Headline results

- **45.1%** of all ride requests go unfulfilled (25.8% No Cars Available + 19.3% Cancelled).
- **Airport** fails mainly on supply: 37.5% of Airport requests get "No Cars Available", peaking in the early morning.
- **City** fails mainly on cancellations: 24.5% of City requests are cancelled, peaking in the evening.
- **Conclusion:** this is a driver-positioning problem, not random bad luck, so it can be fixed with targeted incentives.

---

## 2. Project Structure

| File | Purpose |
|------|---------|
| `generate_data.py` | Creates the synthetic ride-request dataset (6,000 rows plus 20 intentional duplicates) |
| `uber_data.csv` | The generated dataset used by the analysis |
| `uber_analysis.py` | Main EDA script: cleaning, imputation, outlier check, feature engineering, charts, summary |
| `chart1` ... `chart5` (`.png`) | Five charts produced by the analysis script |
| `summary.txt` | Short summary of key findings, written by the analysis script |
| `interview_talking_points.md` | Talking points and likely interview questions |
| `Uber_Ride_Request_Analysis.pptx` | 15-slide presentation of the project |

---

## 3. Tech Stack

- **Python 3.8+**
- **pandas**: loading, cleaning, grouping, aggregating
- **NumPy**: random sampling in the data generator
- **matplotlib**: all charts

---

## 4. How to Run

```bash
# 1. Install dependencies
pip install pandas numpy matplotlib

# 2. Generate the dataset
python generate_data.py        # creates uber_data.csv

# 3. Run the analysis
python uber_analysis.py        # saves 5 charts + summary.txt
```

> **Note:** The dataset is synthetic, modeled on the classic Uber supply-demand case study (City/Airport pickups with Completed / Cancelled / No Cars Available outcomes). To use real data, replace `uber_data.csv` with a file that has the same columns.

---

## 5. Dataset

6,000 ride requests over 5 days (after removing 20 duplicates).

| Column | Description |
|--------|-------------|
| `Request id` | Unique identifier for each ride request |
| `Pickup point` | City or Airport |
| `Driver id` | Assigned driver. Blank when no car was available |
| `Status` | Trip Completed, Cancelled, or No Cars Available |
| `Request timestamp` | When the rider requested the ride |
| `Trip duration (mins)` | Trip length. Only present for completed trips |
| `Drop timestamp` | When the trip ended. Only present for completed trips |

---

## 6. Methodology

### 6.1 Cleaning

- **Duplicates:** removed 20 duplicate rows using `Request id` (6,020 to 6,000 rows).
- **Missing values:** `Driver id` (1,549), `Trip duration` (2,708) and `Drop timestamp` (2,708) are blank on purpose. A request with no driver or no completed trip has no driver id or drop time. These rows are **kept**, because dropping them would remove exactly the failed requests the project studies.

### 6.2 Median imputation (Trip duration only)

The median completed-trip duration is **37.0 minutes**. Missing durations are filled with this value in a *new* column, `Trip duration (mins) [imputed]`, so a model that cannot accept NaN can still be used. The original column is left untouched so the "trip never happened" signal is not lost.

`Driver id` and `Drop timestamp` are **not** imputed, because there is no meaningful value to invent for a driver or trip that never existed.

```python
median_duration = df["Trip duration (mins)"].median()
df["Trip duration (mins) [imputed]"] = df["Trip duration (mins)"].fillna(median_duration)
```

### 6.3 Outlier check (IQR method)

Outliers in trip duration are checked on completed trips using the interquartile range. Values below `Q1 - 1.5 x IQR` or above `Q3 + 1.5 x IQR` are flagged. IQR is used instead of Z-score because the distribution is flat rather than bell-shaped.

**Result:** bounds of `[-8.5, 83.5]` minutes and **0 outliers** out of 3,292 completed trips, so no rows needed to be removed.

```python
Q1 = completed["Trip duration (mins)"].quantile(0.25)
Q3 = completed["Trip duration (mins)"].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
```

### 6.4 Feature engineering

- `hour` and `day_of_week` extracted from the request timestamp.
- `time_slot` buckets: Late Night (12-5 AM), Early Morning (5-10 AM), Daytime (10 AM-5 PM), Evening (5-10 PM), Night (10 PM-12 AM).

---

## 7. Results

### Chart 1: Ride outcomes overall



![Status distribution](chart1_status_distribution.png)



3,292 Completed (54.9%), 1,549 No Cars Available (25.8%), 1,159 Cancelled (19.3%). This is the baseline: nearly half of requests fail, which is large enough to justify a deeper look.

### Chart 2: Demand by hour of day



![Demand by hour](chart2_demand_by_hour.png)



Airport requests peak around 6 AM and City requests peak around 6 PM, with almost no overlap. The two locations have separate rush hours, so they are analyzed separately.

### Chart 3: Unfulfilled requests by time slot



![Gap by time slot](chart3_gap_by_timeslot.png)



Only failed requests are shown. Evening failures (about 1,018) are almost all City, and Early Morning failures (about 865) are almost all Airport. Failures cluster at each location's rush hour, so the pattern is predictable and actionable.

### Chart 4: Outcome rate by pickup point



![Outcome rate by pickup point](chart4_rate_by_pickup_point.png)



Percentages are calculated within each pickup point, so City's larger volume does not distort the comparison. Airport: 37.5% No Cars Available (a supply problem). City: 24.5% Cancelled (a driver-behavior problem). Two different root causes need two different fixes.

### Chart 5: Trip duration distribution



![Trip duration](chart5_trip_duration.png)



A sanity check on completed trips. Every 5-minute bucket from 15 to 60 minutes holds roughly 340-390 trips: a flat (uniform) distribution with no extreme values. This confirms the duration data is clean and that there is no single "typical" trip length.

---

## 8. Business Recommendations

1. **Pre-position drivers at the Airport before 5 AM** using guaranteed minimum fares or surge incentives.
2. **Reduce City evening cancellations** by investigating why drivers decline trips after 5 PM; consider traffic-adjusted pay or penalties for repeat cancellations.
3. **Track the gap rate as a KPI** (currently 45.1%) weekly by pickup point and time slot to measure the impact of any change.

---

## 9. Limitations and Future Work

**Limitations**

- Only 5 days of data, so weekly or seasonal patterns cannot be seen.
- No driver-location data, so "no driver nearby" cannot be separated from "driver online but declined".
- The dataset is synthetic and mirrors a known case study; it is not live production data.

**Next steps**

- Add weather and local-event data to explain demand spikes.
- Add driver-side data (idle time, distance to rider) for root-cause analysis.
- Build a live dashboard that tracks the gap rate in real time.
