# engine-life-predictor
# Engine Life Predictor

At what predicted remaining life should an airline service an engine?
Servicing too early wastes useful flights. Servicing too late risks the failure of an engine.

Status: in progress. Data exploration under way, no finalized model yet.

## Data
NASA C-MAPSS turbofan dataset, subset FD001: 100 training engines, one flight
condition and one fault type (high-pressure compressor wear).
**The data is simulated, not from real aircraft.**

Source: [NASA Open Data Portal](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

## Findings so far
- Engine lifetimes range from 128 to 362 cycles.
- Servicing every engine at the mean lifetime (206 cycles) would be too late
  for 58% of them.
- Servicing at 147 cycles cuts that to about 5%, but wastes many good flights
  on the rest.

No single service age works well, so the next step is to use sensor data.

## How to run
1. Install Python 3.13 and clone this repo.
2. Create an environment: `py -3.13 -m venv .venv`
3. Install packages: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
4. Download `CMAPSSData.zip` from the link above and put `train_FD001.txt`,
   `test_FD001.txt` and `RUL_FD001.txt` in a folder called `data`.
5. Open `notebooks/01_explore.ipynb` and run all cells.