# Engine Life Predictor

At what predicted remaining life should an airline service an engine?
Servicing too early wastes useful flights. Servicing too late risks the failure of an engine.

**Answer:** service an engine when its predicted remaining life falls to 12 cycles or
fewer. Assuming a failure costs 10 times a planned service, this costs **34% less per
cycle flown** than the best fixed service age.

The predictions come from a random forest, which has a typical error (RMSE) of
**20.8 cycles** on NASA's 100 test engines, used only once, at the very end.

## Data
NASA C-MAPSS turbofan dataset, subset FD001: 100 training engines, one flight
condition and one fault type (high-pressure compressor wear).
**The data is simulated, not from real aircraft.**

Source: [NASA Open Data Portal](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

Each row is one flight cycle of one engine: 3 operating settings and 21 sensor
readings (temperatures, pressures, speeds and flows).

## Exploring the data

### Engine lifetimes
- Engine lifetimes range from 128 to 362 cycles.
- Servicing every engine at the mean lifetime (206 cycles) would be too late
  for 58% of them.
- Servicing at 147 cycles cuts that to about 5%, but wastes many good flights
  on the rest.

No single service age works well, so the next step is to use sensor data.

### Choosing the sensors
- 7 of the 24 setting and sensor columns never change, so they are left out.
- The 15 remaining sensors are scored by how far they move between an engine's
  first and last 10 cycles, divided by their normal noise.
- Sensors 9 and 14 (core speed) score highest, but they rise in some engines and
  fall in others, so they are left out.
- The four chosen sensors move in the same direction in all 100 engines:

| Sensor | Measures | As the engine wears | Score |
|---|---|---|---|
| 11 | Static pressure leaving the high-pressure compressor | Rises | 7.5 |
| 12 | Fuel flow divided by sensor 11 | Falls | 6.8 |
| 4 | Exhaust gas temperature | Rises | 6.2 |
| 7 | Total pressure leaving the high-pressure compressor | Falls | 5.9 |

Sensors 4 and 7 fit the physics: a worn compressor delivers less pressure, and the
engine burns more fuel to compensate, so the exhaust gets hotter. The directions of
sensors 11 and 12 are observed in the data, not derived from the physics.

## How the models are tested
- **Target:** flight cycles left before failure, capped at 125. Far from failure the
  sensors barely change, so 125 means "healthy, at least 125 cycles left".
- **Split:** 80 engines for training and 20 for testing, chosen at random with a fixed
  seed. Consecutive cycles of one engine are almost identical, so splitting by row
  would test the model on engines it had already seen.
- **Error measure:** RMSE, the typical prediction error in cycles, with large errors
  counting more. It is calculated in two ways:
  - Score A uses every row of the 20 test engines, to compare models.
  - Score B uses one random cycle per test engine, averaged over 100 draws. This
    copies NASA's test set, where each engine is predicted once, partway through
    its life.

NASA's own test set was kept aside for one final check. The model, its features, the
service threshold and the expected error were written down and pushed before using it.

## Choosing the model
Errors in cycles on the 20 held-out engines (lower is better). Predictions are limited
to 0 to 125, the only values the target can take.

| Model | Score A | Score B |
|---|---|---|
| Always predict the mean | 41.69 | 42.41 |
| Linear regression, 4 sensors | 23.45 | 23.65 |
| Linear regression, 4 sensors and engine age (`cycle`) | 19.90 | 21.19 |
| Linear regression, with rolling features | 19.59 | 20.81 |
| Random forest, 4 sensors and engine age | **18.74** | **20.33** |

- **Engine age** lowers both scores, so it is kept in every later model.
- **Rolling features** (mean and standard deviation of each sensor over the last 10
  cycles) help linear regression slightly but make the forest worse, so the forest does
  not use them.
- **The forest's win is consistent.** In a 5-fold cross-validation grouped by engine, it
  beats linear regression in all 5 folds, with a mean RMSE of 18.4 cycles against 20.7.

The final model has 200 trees and at least 50 rows per leaf.

## When to service
**Policy:** after each cycle, read the prediction and service the engine the first time
it falls to a threshold or lower. Each prediction comes from a forest that was not
trained on that engine.

**Cost:** a planned service costs 1 and a failure costs k = 10. **This ratio is an
assumption, not data.** Policies are compared by cost per 1,000 cycles flown, because
cost per engine alone would reward servicing every engine after its first flight.

| Policy | Cost per 1,000 cycles | Failures out of 100 |
|---|---|---|
| Never service | 48.47 | 100 |
| Best fixed age: 127 cycles | 7.87 | 0 |
| **Predicted remaining life of 12 cycles or fewer** | **5.22** | **0** |

- **Why it is cheaper:** a fixed age has to protect the weakest engine, which fails at
  128 cycles. Predictions treat each engine separately, so engines fly 191 cycles on
  average before service instead of 127, still with no failures.
- **If in doubt, go higher:** a threshold of 20 costs only 4% more, but a threshold of 8
  lets 6 engines fail and costs 49% more.
- **The assumed ratio matters little:** the best threshold is 12 for k = 5, 10, 20 and
  50, and the saving stays between 33% and 34%.

## Final test
The final model was trained on all 100 training engines and used once on NASA's 100 test
engines, with one prediction per engine.

| | RMSE (cycles) |
|---|---|
| Expected beforehand (Score B) | 20.3 |
| **Test result, true life capped at 125** | **20.8** |
| Test result, true life not capped | 21.9 |

The uncapped error is higher because the model never predicts more than 125 cycles.

## Limits
- **The saving may be slightly too high.** The threshold was chosen and evaluated on the
  same 100 engines. NASA's test cannot check it, because those recordings stop before
  the engines fail.
- **The margin can be thin.** At a threshold of 12, two engines are serviced with a single
  cycle left. The policy also assumes service can happen immediately, with no notice.
- **The forest is too optimistic for worn engines,** by about 12 cycles on average when
  20 to 40 cycles are left. This is the costly direction, because it means servicing too
  late.
- **The sensors were chosen using all 100 training engines,** including the 20 held out,
  so the errors in the model table may be slightly too low. The effect is probably small,
  because the four sensors move in the same direction in all 100 engines. The final test
  is not affected.
- **The data is simulated,** with one flight condition and one fault type, so the results
  may not carry over to real engines.

## Possible next steps
Add a notice period between the alarm and the service, and study the engines with the
largest errors.

## How to run
1. Install Python 3.13 and clone this repo.
2. Create an environment: `py -3.13 -m venv .venv`
3. Install packages: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
4. Download `CMAPSSData.zip` from the link above and put `train_FD001.txt`,
   `test_FD001.txt` and `RUL_FD001.txt` in a folder called `data`.
5. Open the notebooks in `notebooks` and run all cells, in this order:
   - `01_explore.ipynb`: engine lifetimes and sensor selection
   - `02_baselines.ipynb`: target, split, scores and first models
   - `03_model.ipynb`: rolling features, random forest and the final test
   - `04_decision.ipynb`: service threshold and comparison of policies (uses the
     predictions saved by `03_model.ipynb`)