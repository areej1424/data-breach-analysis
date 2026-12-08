# Data Breach Analysis

Exploratory analysis of a curated list of notable data breaches (2004-2022): when they happened, which sectors and methods are involved, and which breaches were the largest.

## Dataset
[Data Breaches (Kaggle, The Devastator)](https://www.kaggle.com/datasets/thedevastator/data-breaches-a-comprehensive-list) - 352 breaches with entity, year, records, organization type, method and sources.

## Tools
Python, pandas, matplotlib, Google Colab

## Data Cleaning
- Removed the unnamed index column and the `Sources` column (reference numbers only).
- `Year`: extracted the first 4-digit year (e.g. "2019-2020" became 2019).
- `Records`: converted to numbers; non-numeric entries ("unknown", "63 stores", "235 GB", "TBC") were set to missing, leaving 305 of 352 rows with a known count.
- `Method`: grouped 25 free-text variants into 6 categories (hacked, lost/stolen device, poor security, accidental exposure, inside job, unknown/other).
- `Organization type`: lowercased and kept the 8 most frequent types; the rest became "other".

## Key Findings
- Hacking is the most common method (about 57% of listed breaches); insider and accidental causes together are about 14%.
- Among named sectors, web, healthcare and financial organizations appear most often.
- Healthcare has many breaches but a low median size (about 515K records), while web has the highest median (about 6M).
- Yahoo's 2013 breach (about 3 billion records) is the largest in the list, more than 3x the second.
- About half of the 10 largest breaches are classified as poor security.

## Charts
![Breaches per year](breaches_per_year.png)
![Breaches by sector](breaches_by_sector.png)
![Breaches by method](breaches_by_method.png)
![Top 10 breaches](top10_breaches.png)

## Limitations
- The list is curated (notable breaches only), so counts show which incidents were listed, not the true number of breaches. No conclusions about trends over time.
- The drop after 2020 likely reflects reporting lag.
- 47 rows have unknown record counts and were excluded from size analysis.
- Grouping rare sectors into "other" hides detail (113 rows).
- Method grouping is keyword-based; a few entries (e.g. Truecaller) remain unclassified.

## Notebook
See [data_breach_analysis.ipynb](data_breach_analysis.ipynb) for the full analysis.

## Future Work
- Build an interactive dashboard in Power BI.
- Add a larger or more recent breach dataset for comparison.
- Classify sectors more carefully instead of keeping only the top 8.
