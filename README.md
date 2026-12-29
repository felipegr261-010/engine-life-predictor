# Engine Life Predictor

At what predicted remaining life should an airline service an engine?
Servicing too early wastes useful flights. Servicing too late risks the failure of an engine.

Status: in progress. A first model, linear regression, halves the error of a simple
baseline: 19.9 cycles against 41.7 on engines it has never seen.

## Data
NASA C-MAPSS turbofan dataset, subset FD001: 100 training engines, one flight
condition and one fault type (high-pressure compressor wear).
**The data is simulated, not from real aircraft.**

Source: [NASA Open Data Portal](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

Each row is one flight cycle of one engine: 3 operating settings and 21 sensor
readings (temperatures, pressures, speeds and flows).

## Findings so far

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

## How the models will be tested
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

NASA's own test set is kept aside for one final check.

## First results
Errors in cycles on the 20 held-out engines (lower is better). Predictions are limited
to 0 to 125, the only values the target can take.

| Model | Score A | Score B |
|---|---|---|
| Always predict the mean | 41.69 | 42.41 |
| Linear regression, 4 sensors | 23.45 | 23.65 |
| Linear regression, 4 sensors and engine age (`cycle`) | **19.90** | **21.19** |

Adding the engine's age lowers both scores, so it is kept for later models.

## Limits
- The linear model overestimates remaining life for engines close to failure, by about
  17 cycles on average when 20 to 40 cycles are left. A straight line cannot follow the
  curved pattern in the data. This is the costly direction, because it means servicing
  too late.
- The sensors were chosen using all 100 engines, including the 20 held out for testing,
  so the reported errors may be slightly too low. The effect is probably small, because
  the four sensors move in the same direction in all 100 engines.
- The scores come from a single split of the engines, so they could change with another.

## Next steps
Test whether a random forest and features built from past cycles lower the error, then
find the best point at which to service an engine.

## How to run
1. Install Python 3.13 and clone this repo.
2. Create an environment: `py -3.13 -m venv .venv`
3. Install packages: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
4. Download `CMAPSSData.zip` from the link above and put `train_FD001.txt`,
   `test_FD001.txt` and `RUL_FD001.txt` in a folder called `data`.
5. Open the notebooks in `notebooks` and run all cells:
   - `01_explore.ipynb`: engine lifetimes and sensor selection
   - `02_baselines.ipynb`: target, split, scores and first models