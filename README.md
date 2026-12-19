# Tomorrow's Air, Today

**One forecast. Everyone's own alarm.**

Built for AI Datathon 2026 (Dept. of CSBS, BMSCE, with Siemens) by Anubhav Raj Vardhan and Syed Yaseen.

Most air-quality apps give everyone the same warning. We forecast the **chance that tomorrow's AQI goes above 200** (Poor or worse) from today's readings, and let each person decide how sure the forecast must be before it warns them.

If one missed bad day is as bad as **N** needless alarms, the alarm should ring once the chance reaches **1 / (1 + N)**.

| Who | N | Rings at |
|---|---|---|
| Office worker | 1 | 50% |
| School | 3 | 25% |
| Asthma patient | 10 | about 9% |

## What is inside

| File | What it is |
|---|---|
| `aqi_personal_alarm.rmp` | RapidMiner AI Studio process: trains and compares 3 models, then scores the three alarm levels |
| `mendix/` | Mendix 11 low-code web app (open `AQIwarning.mpr` in Studio Pro) |
| `air_alarm.html` | Offline demo page that runs the full Random Forest (200 trees). Open in Chrome, press F11 |
| `aqi_prepared.csv` | Cleaned dataset, 24,343 rows |
| `city_day.csv` | Raw dataset: 26 Indian cities, Jan 2015 to Jul 2020 ([public copy](https://github.com/adityarc19/aqi-india)) |
| `crosscheck.py` | Data preparation and an independent Python check of the models |
| `Unity_PPT.pptx` | Presentation slides |
| `PERSONAL_ALARM.md` | Demo script and likely judge questions |
| `demo.html` | Optional "beat the model" game |

## Data and method

- **Question:** using readings up to today, will tomorrow's AQI be above 200?
- **Inputs (9):** AQI, 7-day average AQI, PM2.5, PM10, NO2, CO, SO2, O3, month.
- **Target:** `Tomorrow_Unhealthy` (Yes / No).
- **Split by time:** train on 2015-2018 (13,041 rows), test on 2019-2020 (11,302 rows), so the model never sees the future.
- **Missing values:** filled with training-set averages.
- **Models (RapidMiner AI Studio):** Logistic Regression, Decision Tree (depth 6), Random Forest.

## Results

Test years 2019-2020, scores for the "unhealthy" (Yes) class.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline: tomorrow = today (Python) | 93.5% | 81.7% | 82.2% | 0.820 |
| Logistic Regression | 94.9% | 87.6% | 83.2% | 0.853 |
| Decision Tree | 94.6% | 83.8% | 86.4% | 0.851 |
| **Random Forest (our pick)** | 94.8% | 85.8% | 85.2% | 0.855 |

Accuracy alone says little because most days are fine, so guessing "same as today" already scores 93.5%. The hard case is a **sudden bad day**: fine today, above 200 tomorrow. There are 359 of them in the test years, and "same as today" misses all of them.

### Personal alarms (RapidMiner AI Studio, Random Forest)

| Alarm | Sudden bad days caught (of 359) | Needless alarms | Lowering the AQI limit instead* |
|---|---|---|---|
| Office worker (50%) | 92 | 27 | about 28 |
| School (25%) | 161 | 85 | about 61 |
| Asthma patient (9%) | 246 | 332 | about 178 |

\* With the same number of needless alarms (worked out in Python on the same test days).

On 8 cities that have no data before 2019, so the model never trained on them, the school alarm caught 22 of 47 sudden bad days.

## Run it

**RapidMiner**
1. Open `aqi_personal_alarm.rmp` in RapidMiner AI Studio.
2. In the **Read CSV** operator, set the file path to your copy of `aqi_prepared.csv`.
3. Press Run. You get 7 result tabs (three models, three alarms, never-seen cities).

**Mendix**
1. Open `mendix/AQIwarning.mpr` in Mendix Studio Pro 11.17.1.
2. Press Run, then View App.
3. Pick who the warning is for, enter today's AQI, the 7-day average and PM2.5, and press Predict.

**air_alarm.html**
Open it in Chrome or Edge. No install or internet needed.

## Notes and limits

- The Mendix app uses a small 3-level decision tree built in Python (94.8% accuracy, F1 0.852), because it can be written out as a readable microflow. It can disagree with `air_alarm.html`, which runs the full forest.
- Data preparation, the baseline and the cross-checks were done in Python (`crosscheck.py`).
- There is no weather data (wind, rain, temperature), so sudden spikes are hard to catch.
- The data ends in mid-2020 and includes the COVID lockdown. It would need retraining before real use.
- Use Indian (CPCB) AQI values, not the US scale.
- Health advice in the app is general guidance, not medical advice.

## AQI bands (India)

Good 0-50 · Satisfactory 51-100 · Moderate 101-200 · Poor 201-300 · Very Poor 301-400 · Severe 401-500
