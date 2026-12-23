# French diesel prices, 2021-2024

When the cost of diesel changes, do petrol stations cut their prices as fast as they raise them? And what makes one station lastingly more expensive than another?

Final project for the *Advanced Machine Learning* course, CentraleSupélec. The study covers about 10,000 stations and 5 million price reports.

## Main results

1. **No "rockets and feathers" on average.** Cost increases and decreases are passed on at the same speed: 62% within 7 days, 82% within 14 days.
2. **The 2022 state rebate** appears to have been passed on in full in April and September, with a wide margin of error. The November reduction remains poorly explained.
3. **Asymmetry measured station by station is mostly noise.** Simulated stations that are all identical show the same spread.
4. **Four types of stations**, based on price level and how often prices change. 83% of stations keep the same type between 2021 and 2024.
5. **The brand is the main driver of price.** For a comparable location, TotalEnergies is about 7 c/L more expensive than a supermarket. Being on a motorway adds about 10 c/L.

## Contents

| File | Contents |
|---|---|
| `diesel_prices.ipynb` | The full study: code, figures and analysis |
| `data/diesel_daily_2021_2024.parquet` | Last price of the day, by station (18 MB) |
| `data/market_daily_2021_2024.csv` | Costs (Brent, New York diesel), exchange rate, state rebate |
| `data/stations_2021_2024.csv` | Location, services, competition, population |
| `data/station_brands.csv` | Brand of each station (version of 20 December 2026) |

## Running the notebook

Python 3.10 or later is required.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Mac or Linux
pip install -r requirements.txt
jupyter notebook diesel_prices.ipynb
```

Then *Run > Run All Cells*. Allow a few minutes.

## Methods

Distributed-lag regression (increases and decreases kept separate), Huber robust regression, model selection with BIC, event study with placebo dates, simulation, Gaussian mixture and k-means, ridge, random forest and boosting with cross-validation by département.

## Limits

- Cost is measured with New York diesel and Brent, for lack of a free European price. The year 2022 is therefore excluded when measuring speed.
- Brands are those of 2026 and are missing for about one station in ten.
- Volumes sold are unknown, so every station counts the same.
- The files in `data/` are already cleaned. The code that built them from the raw files is not included.
- Station names, addresses and the `services` column keep their original French wording.

## Data sources and licences

- Fuel prices: [prix-carburants.gouv.fr](https://www.prix-carburants.gouv.fr/rubrique/opendata/), Licence Ouverte 2.0.
- Station names and brands: [Chiffrex (chiffrex.fr)](https://www.data.gouv.fr/datasets/6a0f63071a36d728807f9026/), based on OpenStreetMap, © OpenStreetMap contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Only the column names were changed; this file remains under the ODbL.
- Brent and New York diesel: U.S. Energy Information Administration. Euro/dollar: Federal Reserve.
- Town populations: [geo.api.gouv.fr](https://geo.api.gouv.fr).
