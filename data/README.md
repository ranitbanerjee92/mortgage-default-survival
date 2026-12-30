# Data

**The raw data is not included in this repository.** Freddie Mac makes it available under its own terms and conditions, and redistributing it requires separate permission. Read the terms on the download page before you use or share anything derived from it.

## How to get it
1. Go to the Freddie Mac Single-Family Loan-Level Dataset page: <https://freddiemac.com/research/datasets/sf-loanlevel-dataset>
2. Follow the link to the data download (it runs on Freddie Mac's Clarity platform) and register for a free account.
3. Download the **sample** file for the 2007 vintage (`sample_2007.zip`: 50,000 randomly selected loans), plus the **General User Guide** and the **file layout** document.
4. Unzip it. You get two pipe-delimited files with no header row:
   - `sample_orig_2007.txt`: origination file, one row per loan (31 columns)
   - `sample_perf_2007.txt`: performance file, one row per loan per month (35 columns)

## Where to put it
```
data/
├── raw/          <- put sample_orig_2007.txt and sample_perf_2007.txt here
└── processed/    <- intermediate parquet tables written by the notebook
```
Both folders are listed in `.gitignore`, so they are never committed.

## Column names
The files have no headers. The notebook assigns names from the official file layout and documents each field (meaning, valid range, "not available" code) in a data dictionary.
