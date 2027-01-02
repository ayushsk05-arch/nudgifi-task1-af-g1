# nudgifi-task1-af-g1
AI in Finance(Group 1)

### Data Cleaning and Preprocessing

**Contributor:** Sanya Priya  
**Responsibility:** Data Cleaning and Preprocessing

Completed the inspection, cleaning and validation of the historical price dataset covering eight Indian banking stocks and the Nifty 50 index (2016–2025).

**Work completed:**
- Checked for missing values, duplicate dates, zero/negative prices and infinite values.
- Examined date continuity and missing observations across all instruments.
- Identified six dates with missing Nifty 50 values and excluded them to create a common-date dataset.
- Investigated unusually large daily percentage changes and retained them for further analysis instead of automatically removing potential genuine market movements.
- Verified that the input prices were already adjusted for stock splits and dividends; no additional manual adjustment was required.
- Performed final validation of the cleaned dataset.

**Results:**
- Original observations: 2,470
- Final observations: 2,464
- Rows excluded: 6
- Duplicate dates: 0
- Missing values in final dataset: 0
- Zero/negative prices: 0

**Files contributed:**
- `notebooks/02_clean_data.ipynb`
- `data/cleaned_prices.csv`
- `results/cleaning_report.csv`
