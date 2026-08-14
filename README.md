# Asia Conflicts Outlier Detector

A quick look at monthly conflict spikes in Asia using [ACLED](https://acleddata.com/) data. 

It groups events by country-month, flags months that are unusually busy (using IQR), and throws a very simple logistic regression at it to see if those spikes are predictable.

## What it does

- Aggregates events and fatalities by country-month
- Creates a few simple features (month-on-month change, 3-month rolling average, and % violence against civilians)
- Flags outliers: any month where `event_count` is above `Q3 + 1.5*IQR`
- Trains a Logistic Regression to predict those outliers, using a time-based split (before/after May 2017)

## Getting started

1. **Get the data**  
   Download `asia_conflicts.csv` from [ACLED](https://acleddata.com/) and pop it in this folder.

2. **Install requirements**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

3. **Update the file path**  
   Open the script and change the path to wherever you saved the CSV:
   ```python
   df = pd.read_csv("path/to/asia_conflicts.csv")
   ```

4. **Run it**
   ```bash
   python asia_conflicts_analysis.py
   ```

## Notes

- Outliers are just defined by volume (`event_count`) — nothing fancy.
- Uses Logistic Regression mostly because it's quick and easy to read.
- Time split is train: < 2017-05-01, test: >= 2017-05-01.
- Plots a couple of quick charts (countries per month + a correlation heatmap) along the way.
