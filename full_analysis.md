## 🧹 Data Quality Control

**1. Dataset Overview & Completeness**\
Both datasets span January 1, 2006 to December 31, 2025 (7,305 expected daily records) with zero duplicate timestamps. While the raw files contain no explicit NaN values, aligning the series against a complete calendar grid reveals 28 missing dates (0.38%) in the groundwater record.

*Table 1. Missing values*
| Dataset | Expected Days | Observed Rows | Missing Dates | Raw `NaN`s | Post-Merge `NaN`s |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Groundwater** (`water_level`) | 7,305 | 7,277 | 28 | 0 | 28 |
| **Climate** (`prcp`, `tmax`, `tmin`) | 7,305 | 7,305 | 0 | 0 | 0 |

**2. Merged Schema & Data Types**\
The merged DataFrame (df) contains 7,305 rows and 4 columns indexed by a monotonic daily DatetimeIndex (freq='D').

*Table 2. Data Types and NaNs*
| Column | Data Type | Description | Missing Values |
| :--- | :--- | :--- | :---: |
| `date` *(index)* | `datetime64[ns]` | Daily observation timestamp (`2006-01-01` to `2025-12-31`) | 0 |
| `water_level` | `float64` | Daily groundwater level measurement | 28 (0.38%) |
| `prcp` | `float64` | Daily precipitation | 0 |
| `tmax` | `int64` | Daily maximum temperature | 0 |
| `tmin` | `int64` | Daily minimum temperature | 0 |

**3. Groundwater Gap Characterization**\
Instead of immediately imputing the 28 missing groundwater observations, gaps were isolated into consecutive intervals to guide downstream modeling decisions. Four gaps are brief ($\le 5$ days), while a single 17-day gap in Spring 2018 requires dedicated handling during imputation or sequence modeling.

*Table 3. Time Gaps*
| Gap ID | Start Date | End Date | Missing Days | Modeling Consideration |
| :---: | :---: | :---: | :---: | :--- |
| 1 | `2011-04-25` | `2011-04-29` | 5 | Short gap; suitable for linear/spline interpolation |
| 2 | `2016-12-28` | `2016-12-28` | 1 | Single-day gap; negligible impact |
| 3 | `2018-04-23` | `2018-05-09` | **17** | **Extended gap; requires careful imputation or masking** |
| 4 | `2022-10-24` | `2022-10-25` | 2 | Short gap; suitable for linear/spline interpolation |
| 5 | `2024-05-15` | `2024-05-17` | 3 | Short gap; suitable for linear/spline interpolation |

**4. Data Processing & Preparation Workflow Summary**
1. **Ingestion & Standardization:** Loaded raw groundwater and climate CSV files (skipping metadata header rows) and standardized column headers (`date`, `water_level`, `prcp`, `tmax`, `tmin`) by stripping whitespace and converting to lowercase.
2. **Temporal Completeness & Gap Audit:** Evaluated both datasets against a continuous daily calendar grid from `2006-01-01` to `2025-12-31` (7,305 days). Confirmed 100% completeness for climate records and identified 28 omitted dates (0.38%) in the groundwater series distributed across five discrete intervals (ranging from 1 to 17 consecutive days).
3. **Deduplication & Date Normalization:** Normalized timestamps to midnight (`datetime64[ns]`) and enforced strict uniqueness assertions (`0` duplicate dates in either source).
4. **Outer Merge & Reindexing:** Performed a validated one-to-one outer join on `date` and reindexed onto the complete 7,305-day `DatetimeIndex` (`freq='D'`), explicitly exposing the 28 missing groundwater dates as `NaN`s without premature imputation.
5. **Automated Validation:** Verified final dataset integrity via programmatic assertions confirming exact row count (`7,305`), monotonic chronological ordering, index uniqueness, and exact expected missing-value counts (`28` in `water_level`, `0` across climate variables).

## 🔎 Exploratory Time-Series Analysis
**1. Trends**\
The first step is to visualize the temporal behavior of all four variables over the 20-year observation period.

![Vizualising groundwater, precipitation and temperature](images/exploratory_time_series.jpg)

**The groundwater series has several interesting characteristics:**\
Strong temporal persistence: Consecutive observations are generally close to one another, suggesting substantial autocorrelation.\
Fluctuating long-term behavior: Groundwater levels appear to decline or remain relatively low during portions of 2011–2019, followed by generally higher levels during 2020–2025.\
Repeated fluctuations: There are recurring rises and declines, although the annual seasonal pattern is not as visually obvious as it is in the temperature series.\
Abrupt declines: Several sharp downward movements occur throughout the record, particularly around 2011, 2014–2015, 2018–2020, and 2024–2025.

*Implications for modeling:*\
Groundwater persistence makes ARIMA a reasonable starting point. However, the changing level over time suggests that we should investigate trend, stationarity, and potentially changing seasonal behavior before selecting model specifications. Let's not assume that every sharp decline is an outlier. It could represent a genuine hydrological event.

**The precipitation series exhibits:**\
A highly right-skewed appearance, with many low daily values and relatively few large rainfall events.
Irregular precipitation events throughout the observation period.
Several prominent rainfall peaks, including a particularly large event around 2022.
No immediately obvious annual cycle from this 20-year daily plot.

*Implications for modeling:*\
Daily precipitation may have a nonlinear and delayed relationship with groundwater levels.\
We should investigate:
- Lagged precipitation effects.
- Cumulative precipitation over 7, 14, 30, 60, and 90 days.
- Whether precipitation improves groundwater forecasting beyond groundwater's own historical values. This will be particularly important for SARIMAX and LSTM.

**Maximum temp is the clearest seasonal pattern in our figure.**
- Strong annual cycles are visible throughout the entire period.
- Maximum temperatures repeatedly rise and fall in a relatively consistent yearly pattern.
- The seasonal amplitude appears substantial.
- There may be some long-term variation in peak and minimum temperatures, but this needs statistical investigation.

*Implications for modeling:*\
The annual cycle is an important feature to capture. Fourier terms are a particularly reasonable candidate for representing annual seasonality:

$$\sin\left(\frac{2\pi kt}{365.25}\right), \cos\left(\frac{2\pi kt}{365.25}\right)$$
 
We can investigate whether the same annual periodicity exists in groundwater levels.

**Minimum temperature also exhibits a strong annual cycle.**\
Notable characteristics:
- Consistent annual fluctuations.
- Similar timing of seasonal peaks and troughs to maximum temperature.
- Considerable daily variability.
- Some particularly low temperature observations.

An important next step will be to examine the relationship between maximum and minimum temperatures and potentially derive mean temperature:

$$T_{\text{mean}} = \frac{T_{\max}+T_{\min}}{2}$$

We should also consider temperature range:

$$T_{\text{range}} = T_{\max}-T_{\min}$$

These derived variables may be useful later when estimating potential evapotranspiration. One particularly important observation: **temperature seasonality is visually much stronger than groundwater seasonality.**
This does not mean groundwater lacks annual seasonality. Its persistence, hydrological storage, and delayed response to climatic conditions may obscure the annual pattern in the raw series. We need to investigate that rather than assume it.
Let's also plot maximum and minimum temperatures together in a single panel. This will make their seasonal relationship and temperature range easier to examine.

![min and max temp comparison](images/min_and_max_temp_comparison.jpg)

The plot reveals a strong and consistent annual seasonal cycle in both maximum and minimum temperatures throughout the 20-year observation period.\
Pronounced annual seasonality: Both temperature series exhibit recurring yearly peaks and troughs, corresponding to warmer and colder seasons. This pattern is consistent across the entire observation period.\
Similar seasonal behavior: Maximum and minimum temperatures follow broadly synchronized patterns, with maximum temperatures consistently higher than minimum temperatures.\
Temperature variability: Both variables exhibit substantial day-to-day fluctuations, particularly during seasonal transitions.\
Maximum temperatures: Daily maximum temperatures generally reach approximately 80–100 units during warmer periods and decline substantially during colder periods.\
Minimum temperatures: Daily minimum temperatures generally reach approximately 60–75 units during warmer periods, with considerably lower values during colder periods. Several observations fall below zero.\
Temperature range: The difference between maximum and minimum temperatures varies over time, suggesting that daily temperature range is not constant.\
Long-term trend: No obvious sustained upward or downward trend is visually apparent in either series. However, a formal trend analysis is necessary to establish whether long-term changes exist.\
The annual temperature cycles provide strong justification for investigating Fourier terms to represent annual seasonality in forecasting models. We should also calculate mean temperature and temperature range as potential explanatory variables.

**2. Distribution**\
Let's invastigate the distribution of each variable before moving on.

*Table 4. Distribution Metrics*
| Variable | count | mean | median | std | variance | min | max | skewness | kurtosis |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `water_level` | 7277.0 | 20.920 | 20.88 | 0.889 | 0.790 | 18.03 | 23.18 | 0.086 | -0.486 |
| `prcp` | 7305.0 | 0.117 | 0.00 | 0.287 | 0.082 | 0.00 | 3.70 | 4.084 | 22.618 |
| `tmax` | 7305.0 | 63.858 | 66.00 | 19.849 | 393.976 | 4.00 | 101.00 | -0.402 | -0.898 |
| `tmin` | 7305.0 | 45.213 | 46.00 | 17.693 | 313.046 | -11.00 | 78.00 | -0.289 | -0.791 |

![histograms](images/distribution_histograms.jpg)
![boxplots](images/distribution_boxplots.jpg)

*Table 5. Outlier percentage*
| Variable | Q1 | Q3 | IQR | Lower Bound | Upper Bound | Potential Outliers | Outlier Percentage (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `water_level` | 20.27 | 21.52 | 1.25 | 18.395 | 23.395 | 7 | 0.096 |
| `prcp` | 0.00 | 0.07 | 0.07 | -0.105 | 0.175 | 1308 | 17.906 |
| `tmax` | 48.00 | 81.00 | 33.00 | -1.500 | 130.500 | 0 | 0.000 |
| `tmin` | 31.00 | 61.00 | 30.00 | -14.000 | 106.000 | 0 | 0.000 |

*Table 6. Precipitation Metrics*
| Metric | Value | Percentage |
| :--- | :---: | :---: |
| **Total Observations** | 7,305 | 100.00% |
| **Zero Precipitation Days** | 4,547 | 62.25% |
| **Positive Precipitation Days** | 2,758 | 37.75% |
| **Maximum Daily Precipitation** | 3.70 in | — |

**Distribution Summary**\
The distributional characteristics of groundwater and climate variables were examined using descriptive statistics, histograms, and boxplots over the 2006–2025 observation period.\
Groundwater levels exhibited an approximately symmetric, unimodal distribution, with a mean of 20.920 and a median of 20.88. The skewness coefficient of 0.086 indicated minimal asymmetry, while the excess kurtosis of -0.486 suggested relatively lighter tails than a normal distribution.\
Precipitation exhibited a strongly positively skewed distribution, with a skewness coefficient of 4.084 and excess kurtosis of 22.618. Approximately 62.25% of daily observations recorded zero precipitation, demonstrating a substantial concentration of dry days. This distribution was characterized by numerous zero and relatively small precipitation values, alongside a limited number of larger rainfall events.\
Maximum and minimum temperatures exhibited moderately negatively skewed distributions, with skewness coefficients of -0.402 and -0.289, respectively. Their histograms displayed multiple concentrations, reflecting the influence of seasonal temperature variability across the observation period.\
The interquartile range (IQR) method identified seven potential groundwater outliers and 1,308 potential precipitation outliers. No observations were classified as potential outliers for maximum or minimum temperature using the same criterion. These observations were retained because statistical outliers do not necessarily represent measurement errors or physically implausible events.\
Overall, the distribution analysis demonstrated substantial differences among the variables, particularly the zero-inflated and positively skewed precipitation distribution and the seasonally influenced temperature distributions. These characteristics were considered in the subsequent time-series analysis and forecasting methodology.

**3. Rolling Statistics**\
Now we'll investigate how the average level and variability of groundwater and climate variables change over time.
Rolling statistics are particularly useful because the descriptive statistics summarize the entire 2006–2025 period. They do not show whether the mean or variability changed between individual years or shorter periods.

I'll calculate two statistics:
- Rolling mean: measures the local average over a specified time window.
- Rolling standard deviation: measures local variability over that window.

I'll use four window lengths:
- 7 days Short-term fluctuations
- 30 days Approximately monthly behavior
- 90 days Medium-term variability
- 365 days Annual-scale behavior

Important methodological decision: I'll use trailing (not centered) windows, so each rolling statistic uses only the current and preceding observations. I'll also preserve the 28 missing groundwater values rather than interpolating them. A window will be calculated only if at least 90% of its expected observations are available.

![rolling means](images/rolling_means.jpg)
![rolling st dev ](images/rolling_standard_deviations.jpg)

**Rolling Statistics Summary**\
Rolling means and rolling standard deviations were calculated using trailing windows of 7, 30, 90, and 365 days to investigate temporal changes in the central tendency and variability of groundwater and climate variables over the 2006–2025 study period. A minimum of 90% valid observations was required for each rolling window.\
The groundwater rolling mean exhibited noticeable temporal variations. Relatively elevated levels were observed during parts of 2006–2011, followed by a general decline during approximately 2012–2019. An increase in the annual rolling mean was subsequently observed toward the end of the study period. These patterns indicate changes in the local average groundwater level over time.\
The groundwater rolling standard deviation also varied considerably. Several periods of elevated variability were observed, particularly around 2011–2012 and 2020–2021. These fluctuations suggest that groundwater variability was not uniform throughout the observation period.\
Precipitation exhibited substantial short-term fluctuations in both its rolling mean and rolling standard deviation. However, its 365-day rolling mean and standard deviation were comparatively stable, indicating less pronounced changes in annual-scale precipitation characteristics.\
Maximum and minimum temperatures displayed pronounced recurring annual cycles in their rolling means. Their 365-day rolling means were considerably smoother, reflecting the relatively consistent seasonal temperature pattern across the study period. The corresponding annual rolling standard deviations were influenced by the full seasonal temperature range contained within each 365-day window.\
Overall, the rolling-statistics analysis revealed temporal changes in groundwater behavior and strong annual seasonality in temperature. These findings provide motivation for further investigation using autocorrelation analysis, seasonal decomposition, and formal stationarity tests.

**4. Autocorrelation Function (ACF) and Partial Autocorrelation Function (PACF)**\
In this section, we'll investigate the temporal dependence structure of groundwater and climate variables. This is a particularly important because groundwater levels are highly persistent. ACF and PACF analysis will help understand how strongly current observations depend on previous observations and identify potential autoregressive and moving-average structures for ARIMA-family models.

I'll examine:
- Groundwater ACF and PACF in its original form.
- Groundwater ACF and PACF after first differencing.
- ACF and PACF of precipitation and temperature.
- Long-lag autocorrelation, especially around the annual lag of 365 days.

**Important reminder:** the groundwater series contains 28 missing calendar dates. We should not simply use .dropna() on the entire series before calculating autocorrelation, doing so would compress the time axis and make observations separated by missing days appear adjacent.

I'll therefore use two approaches:
- For ACF, use the original daily index and Statsmodels' missing="conservative" option.
- For PACF, use the longest uninterrupted segment of daily groundwater observations. PACF does not provide the same missing-data handling option. For first differences, we'll preserve the daily index and identify uninterrupted segments again. This avoids treating observations across a missing interval as consecutive days.

![original acf and pacf](images/groundwater_acf_pacf_original.jpg)
![first diff acf and pacf](images/groundwater_acf_pacf_first_difference.jpg)
![climate acf and pacf](images/climate_acf_pacf.jpg)
![long lag acf](images/long_lag_acf.jpg)

**ACF&PACF Summary**\
Groundwater has strong temporal persistence. Its original ACF declines very slowly, indicating that past groundwater observations contain substantial information about future levels.\
First differencing reduces groundwater persistence. The differenced ACF becomes much smaller after the first few lags, suggesting that differencing may help achieve stationarity.\
Temperature has strong annual seasonality. Both maximum and minimum temperatures exhibit pronounced annual patterns, with high autocorrelation around 365-day and 730-day lags.\
Precipitation has weak daily autocorrelation. Its ACF and PACF values are generally small, suggesting that daily precipitation is less predictable from its own recent history through a simple linear relationship.\
Groundwater also exhibits annual periodicity. Its long-lag ACF shows repeating peaks and troughs, suggesting that seasonal processes may influence groundwater dynamics.

**5. STL decomposition**\
Now I will examine the underlying trend, seasonal patterns, and irregular fluctuations in the groundwater and climate time series. STL stands for Seasonal and Trend decomposition using Loess. It decomposes an observed time series into three components:

$$Y_t = T_t + S_t + R_t$$

Where:
- $Y_t$: Observed time series.
- $T_t$: Trend component, representing long-term movement.
- $S_t$: Seasonal component, representing recurring patterns.
- $R_t$: Residual component, representing variation not explained by trend or seasonality.

![groundwater stl](images/groundwater_level_stl_decomposition.jpg)
![max temp stl](images/maximum_temperature_stl_decomposition.jpg)
![min temp stl](images/minimum_temperature_stl_decomposition.jpg)
![precip monthly seasonality](images/precipitation_monthly_seasonality.jpg)

**STL Decomposition Summary**\
STL decomposition was applied to the groundwater-level, maximum-temperature, and minimum-temperature time series using an annual seasonal period of 365 days and a robust fitting procedure. Precipitation was examined separately using its mean monthly climatological totals because its intermittent and zero-inflated daily distribution makes a monthly seasonal profile more informative for this stage of the analysis.\
The groundwater decomposition identified substantial multi-year variation in the underlying trend. Groundwater levels generally declined during the earlier part of the record, reached a relatively low and stable period around 2014–2018, and subsequently experienced periods of recovery and decline. A pronounced increase occurred during 2023–2024, followed by a reduction toward the end of 2025. In addition to this long-term variation, the seasonal component exhibited a recurring annual pattern. The residual component contained several pronounced deviations, indicating that short-term groundwater fluctuations were not fully explained by the estimated trend and seasonal components.\
The maximum- and minimum-temperature decompositions both revealed strong and regular annual seasonal cycles. Their trend components displayed broadly similar multi-year fluctuations, including declines around 2009 and 2014 and increases during parts of the later record. Their residual components retained substantial short-term variability, reflecting daily temperature fluctuations not captured by the smooth trend and recurring annual cycle.\
The precipitation climatology showed a non-uniform distribution of monthly precipitation totals. June and July had the highest mean monthly totals, while November had the lowest. March and May also exhibited relatively high mean precipitation. This seasonal distribution suggests that precipitation availability varies considerably throughout the year and may influence groundwater dynamics through seasonal and delayed recharge processes.\
Overall, the decomposition demonstrates that the dataset contains multiple temporal components: long-term variation, recurring annual seasonality, and irregular short-term fluctuations. Annual seasonal terms should therefore be considered in the forecasting models, while the possible delayed influence of precipitation and temperature should be investigated separately. The groundwater interpolation performed for STL was restricted to the decomposition procedure and did not modify the original dataset.

**6. Annual Seasonality and Seasonal Comparisons**\
The STL decomposition has shown that annual seasonality is present, particularly in maximum and minimum temperature. In this section, we will examine the annual pattern more directly by comparing observations across the 12 calendar months.

![mean_seasonal_climatology](images/mean_seasonal_climatology.jpg)
![seasonal_comparisons_groundwater_climate](images/seasonal_comparisons_groundwater_climate.jpg)

**Seasonality Summary**\
Seasonal comparisons were conducted to examine the annual variability of groundwater levels and climate variables at the monitoring site in Columbus, Ohio. The dataset was divided into four meteorological seasons: winter (December–February), spring (March–May), summer (June–August), and autumn (September–November). To ensure consistent comparisons, complete seasonal years from 2007 to 2025 were included, resulting in 19 observations for each season.\
The seasonal groundwater analysis revealed a distinct annual pattern. The highest mean groundwater level occurred during autumn (21.628), followed by summer (20.946), winter (20.872), and spring (20.134). Thus, spring exhibited the lowest average groundwater level, whereas autumn exhibited the highest. The difference between the autumn and spring means was approximately 1.494 units. Autumn also showed the greatest inter annual variability, with a standard deviation of 0.716, while spring had the lowest standard deviation of 0.424.\
Seasonal precipitation totals exhibited a different distribution. Summer recorded the highest mean seasonal precipitation (12.701), followed by spring (12.086), winter (9.244), and autumn (8.568). The relatively high standard deviations during spring, summer, and autumn indicate substantial inter annual variability in seasonal precipitation. Therefore, precipitation conditions vary considerably between years, even within the same season.\
The temperature variables displayed pronounced seasonal differences. Mean maximum and minimum temperatures were highest during summer, at 84.463 and 64.723, respectively, and lowest during winter, at 40.232 and 25.300. Spring and autumn exhibited intermediate temperature conditions. The relatively narrow temperature distributions across years indicate that the seasonal temperature pattern was comparatively consistent throughout the study period.\
An important observation is that the seasonal maximum in precipitation did not coincide with the seasonal maximum in groundwater level. Although summer had the highest mean precipitation, autumn had the highest mean groundwater level. Furthermore, spring had the lowest mean groundwater level despite receiving relatively high seasonal precipitation. This difference in seasonal timing may indicate delayed groundwater responses to precipitation, potentially associated with infiltration and subsurface water movement. However, seasonal comparisons alone cannot establish a causal relationship or determine the actual response time.\
Overall, the seasonal analysis demonstrates that groundwater levels and climate variables exhibit distinct annual patterns. Groundwater levels are generally lowest in spring and highest in autumn, while precipitation is greatest during summer. These findings highlight the importance of considering seasonal effects and potential delayed meteorological influences when developing groundwater forecasting models. Further investigation using lagged and cumulative precipitation variables is necessary to characterize the temporal relationship between climate conditions and groundwater-level fluctuations.
