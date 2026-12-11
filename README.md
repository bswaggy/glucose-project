# Predicting low blood sugar 30 minutes ahead

This project uses the HUPA-UCM dataset, which has continuous glucose monitor (CGM) readings, insulin, carbs, steps, heart rate and sleep for 25 people with type 1 diabetes. It covers the standard clinical glucose measures, glucose patterns around meals, exercise and sleep, and a simple model that predicts a low blood sugar 30 minutes before it starts. The model is evaluated by how many real lows it catches and how many false alarms it gives per day.

## Results

On five patients the model never saw, it caught 129 of 134 lows (96.3 percent) with 3.89 false alarms per day.

| Measure | Result |
|---|---|
| Lows caught | 129 of 134 (96.3%) |
| False alarms | 500 over 128.6 days, 3.89 per day |
| Warning time | 30 minutes before the low starts |
| Model | Logistic regression, 5 features |
| Threshold | 0.11, picked on separate validation patients |

Some other findings:

- Only 8 of the 25 patients are in range (70 to 180 mg/dL) more than 70 percent of the time.
- Glucose peaks 60 minutes after a meal at about 20 mg/dL higher than at meal time, and drops to its lowest point 85 minutes after exercise starts.
- On average glucose looks about the same awake and asleep, but 13 patients are in range more while asleep and 12 are in range less.

## Notebooks

| Notebook | What it does |
|---|---|
| `notebooks/01_load_data.ipynb` | load the 25 patient files, check the data, save one combined file |
| `notebooks/02_clinical_metrics.ipynb` | time in range, mean glucose, CV, time below and above range, GMI |
| `notebooks/03_context_patterns.ipynb` | glucose around meals, exercise and sleep |
| `notebooks/04_model.ipynb` | define lows, build features, train the model, evaluate the alarms |

## Data

The data is the HUPA-UCM Diabetes Dataset (Hidalgo et al., Data in Brief, 2024), available on [Mendeley Data](https://data.mendeley.com/datasets/3hbcscwz44/1). It is not included in this repo.

- There are 309,392 rows on a 5 minute grid. There are no duplicate timestamps, and every row is exactly 5 minutes after the one before.
- According to the paper, the CGM recorded glucose every 15 minutes and the authors filled in the 5 minute values with linear interpolation. Carbs are in servings, where 1 serving is 10 g.
- One patient has about a year and a half of data while most have around two weeks. Every measure is calculated per patient first and then averaged across patients.
- Sleep is not in the main files, so sleep times come from the raw Fitbit night files (975 nights).

## Clinical measures (02)

Measures calculated for each patient: time in range (70 to 180), time below range (under 54 and under 70), time above range (over 180 and over 250), mean glucose, standard deviation, coefficient of variation (CV) and GMI.

| Measure | Average patient | Patients meeting the target |
|---|---|---|
| Time in range | 60.7% | 8 of 25 (above 70%) |
| CV | 39.6% | 10 of 25 (36% or less) |

The average patient's mean glucose is 155.3 mg/dL, and 8 of 25 patients keep their time below 70 under the 4 percent target.

One patient has one of the lowest mean glucose levels (113.5 mg/dL) but a CV of 52.1 percent and spends 23.9 percent of the time below 70.

## Meals, exercise and sleep (03)

Glucose is taken from 30 minutes before to 3 hours after each meal and each exercise bout, averaged for each patient, and then averaged across patients. The shaded band is the middle 50 percent of patients.

![Glucose around meals](figures/meals.png)

Glucose peaks 60 minutes after a meal at 20.1 mg/dL higher than at meal time. It falls over the next 2 hours, but 3 hours later it is still higher than before the meal.

![Glucose around exercise](figures/exercise.png)

Exercise is defined as at least 300 steps per 5 minutes for at least 15 minutes, which gives 855 bouts across 24 patients. Glucose is already dropping before exercise starts, hits its lowest point 85 minutes after the start at 18.7 mg/dL lower, and then slowly comes back up.

For sleep, patients are in range 61.2 percent of the time awake and 59.7 percent asleep, and mean glucose is 157.6 awake and 148.0 asleep. 13 patients are in range more while asleep and 12 less.

## Predicting lows (04)

A low is when glucose is under 70 mg/dL for three readings in a row (15 minutes). This matches the start rule of the consensus definition of a CGM hypoglycemic event. That gives 1,281 lows. For every reading, the label is whether a low starts in the next 30 minutes. Readings taken during a low are removed.

The model only uses information available at the time of the prediction:

- current glucose
- change in glucose over the last 15 minutes
- insulin in the last 2 hours
- carbs in the last 2 hours
- steps in the last 2 hours

The data is split by patient so the model is always tested on people it has not seen: 15 patients for training, 5 for validation (78 lows) and 5 for testing (134 lows). The model is a logistic regression on standardized features. Current glucose is by far the strongest predictor and falling glucose adds to the risk. Insulin, carbs and steps have small effects, and these are associations, not causes.

## Evaluating the alarms

An alarm goes off when the predicted probability is above the threshold, with a 30 minute cooldown. A low counts as caught if there was an alarm in the 30 minutes before it started. A false alarm is an alarm with no low starting in the next 30 minutes. False alarms are given per day of monitoring time when glucose was not low.

The threshold is chosen on the validation patients using a rule set before looking at the results: the fewest false alarms per day that still catches at least 90 percent of lows.

| Threshold | Lows caught (validation) | False alarms per day |
|---|---|---|
| 0.10 | 91.0% | 3.98 |
| 0.11 | 91.0% | 3.64 |
| 0.12 | 89.7% | 3.39 |
| 0.15 | 88.5% | 2.62 |
| 0.20 | 83.3% | 1.88 |

The rule picks 0.11. The test patients are then run once at that threshold: 129 of 134 lows caught with 3.89 false alarms per day. It catches almost every low, but about 4 false alarms a day could lead a patient to start ignoring the warnings.

## Limitations

- Glucose was measured every 15 minutes and interpolated to 5 minutes. A 15 minute low might only be one or two real readings, and an interpolated value partly depends on the next real reading, so the real warning time is somewhat less than 30 minutes.
- Missing steps, carbs and insulin were set to 0 in the dataset, so 0 can mean nothing was recorded. Three patients logged no carbs at all.
- Only the start rule of the consensus low definition is used. The full definition also says a low ends after 15 minutes back above 70, so a short recovery followed by another dip counts as two lows here. This affects a small number of lows.
- One patient has 57 percent of all the lows. They were kept in training and never used for validation or testing.
- There are only 78 validation lows and 134 test lows, so the results are noisy. The test patients were easier than the validation patients (96 vs 91 percent caught). The 90 percent target is a design choice.
- A low counts as caught no matter how early the alarm came in the 30 minute window.
- Exercise is based on steps only and meals are based on logged carbs.
- This is a small project on 25 people, not a tested medical alarm.

## Running it

Install the packages (Python 3.13):

```bash
python3 -m venv notebooks/.venv
source notebooks/.venv/bin/activate
pip install -r requirements.txt
```

Download the dataset from [Mendeley Data](https://data.mendeley.com/datasets/3hbcscwz44/1) and put the files here:

- `data/raw/` for the 25 preprocessed patient files (`HUPA0001P.csv` and so on)
- `data/raw/sleep/` for the Fitbit `*_night.csv` files from the dataset's Raw_Data folder

Notebook 01 creates `data/processed/`. Then run the notebooks in order from inside `notebooks/`, starting with 01.

## Reference

Hidalgo, J. I. et al. (2024). HUPA-UCM diabetes dataset. Data in Brief, 55, 110559. https://doi.org/10.1016/j.dib.2024.110559
