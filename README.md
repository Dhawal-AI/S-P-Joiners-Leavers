# S&P Joiners & Leavers Project

An event-driven equity research project studying **S&P 500 additions and deletions**. The notebook combines a joiners/leavers event file with CRSP daily stock data to:

* clean and standardize the event list,
* filter relevant stock return data,
* run an event study around inclusion/exclusion dates,
* build a simple **omniscient** long/short backtest,
* train a **logistic regression** model to predict joiners and leavers,
* compare the predicted strategy against the omniscient benchmark.

## Project Idea

The core hypothesis is that S&P 500 inclusion and deletion events create predictable return patterns around the announcement / event window. The project tests that idea in two ways:

1. **Event study** — measure average returns around the event date.
2. **Trading strategy** — go long likely joiners and short likely leavers.

## Data

The notebook expects two main inputs:

* `joiners_leavers.xlsx` / `joiners_leavers.csv` — event list with ticker, date, and status
* `daily.csv` — CRSP-style daily stock data with columns such as:

  * `PERMNO`
  * `Ticker`
  * `DlyCalDt`
  * `DlyRet`

## Workflow

### 1) Clean event data

* Loads the Excel file
* Strips whitespace from column names
* Extracts the ticker from `Code`
* Converts `Date` into a proper datetime field
* Creates a clean event table with:

  * `ticker`
  * `event_date`
  * `type` (`joiner` or `leaver`)

### 2) Filter CRSP daily returns

* Reads the CRSP daily file in chunks
* Keeps only the tickers that appear in the event list
* Renames columns into a cleaner format:

  * `permno`
  * `ticker`
  * `date`
  * `ret`

### 3) Event study

* Merges stock returns with event dates
* Computes event time:

  * `tau = date - event_date`
* Keeps an event window around the event date
* Calculates average returns around joiner and leaver events

### 4) Omniscient backtest

A benchmark strategy that assumes perfect knowledge of the event classification:

* long the joiners
* short the leavers
* compute daily portfolio returns
* track cumulative return, volatility, Sharpe ratio, and drawdown

### 5) Prediction model

A more realistic strategy using simple features:

* `ret_60` — 60-day cumulative return
* `vol_20` — 20-day volatility
* `mom_20` — 20-day momentum
* `vol_60` — 60-day volatility

The notebook then:

* trains two logistic regression models:

  * one for joiners
  * one for leavers
* scales features with `StandardScaler`
* uses probability thresholds to create long and short signals
* compares the prediction-based portfolio to the omniscient one

## Outputs

The notebook produces:

* a cleaned event CSV
* a filtered CRSP dataset
* event study charts
* cumulative return plots
* drawdown plots
* a comparison table for the prediction and omniscient strategies

## Results Reported in the Notebook

Performance metrics include:

* average daily return
* volatility
* Sharpe ratio
* maximum drawdown

## Repository Structure

```text
.
├── working.ipynb
├── joiners_leavers.xlsx
├── joiners_leavers.csv
├── daily.csv
├── filtered_crsp.csv
├── events_clean.csv
└── README.md
```

## Requirements

* pandas
* numpy
* matplotlib
* scikit-learn
* openpyxl
* tqdm

## How to Run

1. Place the input data files in the project folder.
2. Open the notebook.
3. Run the cells in order.
4. Review the charts and performance outputs.

## Notes

* The project uses **ticker matching** to link events with CRSP data.
* The notebook contains both an **event study** and a **simple predictive trading test**.
* The “omniscient” strategy is a benchmark, not a realistic live strategy.

## Disclaimer

This project is for research and educational purposes only. It is not investment advice.
