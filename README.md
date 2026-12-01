<div align="left">

# Predicting Groundwater Levels in Columbus, OH
**Time series analysis and forecasting of groundwater levels using historical hydrological (USGS) and meteorological (NOAA) data.**

</div>

---

## 📌 Project Overview
* **Objective:** Forecast groundwater level fluctuations in **Columbus, Ohio** using multi-year time series modeling.
* **Data Sources:** [USGS National Water Information System](https://usgs.gov) (groundwater depth) & [NOAA National Centers for Environmental Information](https://noaa.gov) (precipitation & temperature).
* **Methodology:** Time series decomposition, stationarity testing, and statistical forecasting via `statsmodels`.

## Data Processing & Quality Control

1. Dataset Overview & Completeness

Both datasets span January 1, 2006 to December 31, 2025 (7,305 expected daily records) with zero duplicate timestamps. While the raw files contain no explicit NaN values, aligning the series against a complete calendar grid reveals 28 missing dates (0.38%) in the groundwater record.

| Dataset | Expected Days | Observed Rows | Missing Dates | Raw `NaN`s | Post-Merge `NaN`s |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Groundwater** (`water_level`) | 7,305 | 7,277 | 28 | 0 | 28 |
| **Climate** (`prcp`, `tmax`, `tmin`) | 7,305 | 7,305 | 0 | 0 | 0 |

2. Merged Schema & Data Types

The merged DataFrame (df) contains 7,305 rows and 4 columns indexed by a monotonic daily DatetimeIndex (freq='D').

| Column | Data Type | Description | Missing Values |
| :--- | :--- | :--- | :---: |
| `date` *(index)* | `datetime64[ns]` | Daily observation timestamp (`2006-01-01` to `2025-12-31`) | 0 |
| `water_level` | `float64` | Daily groundwater level measurement | 28 (0.38%) |
| `prcp` | `float64` | Daily precipitation | 0 |
| `tmax` | `int64` | Daily maximum temperature | 0 |
| `tmin` | `int64` | Daily minimum temperature | 0 |

3. Groundwater Gap Characterization

Instead of immediately imputing the 28 missing groundwater observations, gaps were isolated into consecutive intervals to guide downstream modeling decisions. Four gaps are brief ($\le 5$ days), while a single 17-day gap in Spring 2018 requires dedicated handling during imputation or sequence modeling.

| Gap ID | Start Date | End Date | Missing Days | Modeling Consideration |
| :---: | :---: | :---: | :---: | :--- |
| 1 | `2011-04-25` | `2011-04-29` | 5 | Short gap; suitable for linear/spline interpolation |
| 2 | `2016-12-28` | `2016-12-28` | 1 | Single-day gap; negligible impact |
| 3 | `2018-04-23` | `2018-05-09` | **17** | **Extended gap; requires careful imputation or masking** |
| 4 | `2022-10-24` | `2022-10-25` | 2 | Short gap; suitable for linear/spline interpolation |
| 5 | `2024-05-15` | `2024-05-17` | 3 | Short gap; suitable for linear/spline interpolation |

## Data Processing & Preparation Workflow Summary

1. **Ingestion & Standardization:** Loaded raw groundwater and climate CSV files (skipping metadata header rows) and standardized column headers (`date`, `water_level`, `prcp`, `tmax`, `tmin`) by stripping whitespace and converting to lowercase.
2. **Temporal Completeness & Gap Audit:** Evaluated both datasets against a continuous daily calendar grid from `2006-01-01` to `2025-12-31` (7,305 days). Confirmed 100% completeness for climate records and identified 28 omitted dates (0.38%) in the groundwater series distributed across five discrete intervals (ranging from 1 to 17 consecutive days).
3. **Deduplication & Date Normalization:** Normalized timestamps to midnight (`datetime64[ns]`) and enforced strict uniqueness assertions (`0` duplicate dates in either source).
4. **Outer Merge & Reindexing:** Performed a validated one-to-one outer join on `date` and reindexed onto the complete 7,305-day `DatetimeIndex` (`freq='D'`), explicitly exposing the 28 missing groundwater dates as `NaN`s without premature imputation.
5. **Automated Validation:** Verified final dataset integrity via programmatic assertions confirming exact row count (`7,305`), monotonic chronological ordering, index uniqueness, and exact expected missing-value counts (`28` in `water_level`, `0` across climate variables).

## Exploratory Time-Series Analysis

![Vizualising groundwater, precipitation and temperature](images/exploratory_time_series.jpg)

**The groundwater series has several interesting characteristics:**

Strong temporal persistence: Consecutive observations are generally close to one another, suggesting substantial autocorrelation.
Fluctuating long-term behavior: Groundwater levels appear to decline or remain relatively low during portions of 2011–2019, followed by generally higher levels during 2020–2025.
Repeated fluctuations: There are recurring rises and declines, although the annual seasonal pattern is not as visually obvious as it is in the temperature series.
Abrupt declines: Several sharp downward movements occur throughout the record, particularly around 2011, 2014–2015, 2018–2020, and 2024–2025.

*Implications for modeling:*

Groundwater persistence makes ARIMA a reasonable starting point. However, the changing level over time suggests that we should investigate trend, stationarity, and potentially changing seasonal behavior before selecting model specifications. Let's not assume that every sharp decline is an outlier. It could represent a genuine hydrological event.

**The precipitation series exhibits:**

A highly right-skewed appearance, with many low daily values and relatively few large rainfall events.
Irregular precipitation events throughout the observation period.
Several prominent rainfall peaks, including a particularly large event around 2022.
No immediately obvious annual cycle from this 20-year daily plot.

*Implications for modeling:*

Daily precipitation may have a nonlinear and delayed relationship with groundwater levels.

We should investigate:

- Lagged precipitation effects.
- Cumulative precipitation over 7, 14, 30, 60, and 90 days.
- Whether precipitation improves groundwater forecasting beyond groundwater's own historical values. This will be particularly important for SARIMAX and LSTM.

**Maximum temp is the clearest seasonal pattern in our figure.**

- Strong annual cycles are visible throughout the entire period.
- Maximum temperatures repeatedly rise and fall in a relatively consistent yearly pattern.
- The seasonal amplitude appears substantial.
- There may be some long-term variation in peak and minimum temperatures, but this needs statistical investigation.

*Implications for modeling:*

The annual cycle is an important feature to capture. Fourier terms are a particularly reasonable candidate for representing annual seasonality:

$$\sin\left(\frac{2\pi kt}{365.25}\right), \cos\left(\frac{2\pi kt}{365.25}\right)$$
 
We can investigate whether the same annual periodicity exists in groundwater levels.

**Minimum temperature also exhibits a strong annual cycle.**

Notable characteristics:

- Consistent annual fluctuations.
- Similar timing of seasonal peaks and troughs to maximum temperature.
- Considerable daily variability.
- Some particularly low temperature observations.

An important next step will be to examine the relationship between maximum and minimum temperatures and potentially derive mean temperature:

$$T_{\text{mean}} = \frac{T_{\max}+T_{\min}}{2}$$
 
We should also consider temperature range:

$$T_{\text{range}} = T_{\max}-T_{\min}$$

These derived variables may be useful later when estimating potential evapotranspiration. One particularly important observation: *temperature seasonality is visually much stronger than groundwater seasonality.*

This does not mean groundwater lacks annual seasonality. Its persistence, hydrological storage, and delayed response to climatic conditions may obscure the annual pattern in the raw series.

We need to investigate that rather than assume it.

Let's also plot maximum and minimum temperatures together in a single panel. This will make their seasonal relationship and temperature range easier to examine.
