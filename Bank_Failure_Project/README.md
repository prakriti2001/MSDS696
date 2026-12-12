# Financial Indicators of U.S. Bank Failure

`analysis.py` regenerates the analysis. `build.py` optionally generates the Word report, discussion guide, and slides. Both input snapshots are included.

```text
FINANCIAL INDICATORS OF U.S. BANK FAILURE | MSDS 696
Prakriti Dahal | Practicum II

WINDOWS POWERSHELL
Extract the ZIP and open PowerShell in the folder containing analysis.py.
Use Python 3.12, which was used to test this submission.
  py -3.12 -m venv .venv
  .\.venv\Scripts\python.exe -m pip install -r requirements.txt
  .\.venv\Scripts\python.exe analysis.py
  .\.venv\Scripts\python.exe build.py

MACOS OR LINUX
  python3.12 -m venv .venv
  .venv/bin/python -m pip install -r requirements.txt
  .venv/bin/python analysis.py
  .venv/bin/python build.py

The analysis writes CSVs beside analysis.py and charts in figures/.
Success ends with ALL ARITHMETIC AND COHORT ASSERTIONS PASSED.
build.py regenerates the final report, discussion guide and deck.
Run the commands in an extracted copy because generated files are overwritten.
Installing dependencies requires internet access. Analysis uses the local CSVs.

DATA SOURCES
FDIC_Financials_2010_2025.csv is the supplied BankFind financial snapshot,
with 377,390 bank-quarter records across 64 quarters (2010–2025).
FDIC BankFind Financials API documentation: https://api.fdic.gov/banks/docs
download-data.csv is the supplied FDIC Failed Bank List snapshot, with
578 records and a latest listed closure of September 25, 2026.
Source page: https://www.fdic.gov/bank-failures/failed-bank-list
Week 2 records an October 27, 2026 download date for the two sources.
This package starts from the supplied 2010–2025 extract. The original
2007–2025 financial file and its acquisition script are unavailable here.

OUTPUTS
audit.csv documents source and eligible cohort counts.
descriptive.csv compares threshold-based groups by period.
equity_quartiles.csv and equity_quartile_difference.csv contain the
proposal's lowest versus highest equity-to-assets quartile comparison.
clustered_odds.csv gives adjusted training-period odds ratios.
model_metrics.csv contains pooled and annual holdout scores and exit sensitivity.
bootstrap.csv gives paired bank bootstrap intervals for pooled Brier differences.
alerts.csv shows the illustrative top 1% per-quarter workload.
holdout_predictions.csv includes report-level predictions and outcome labels.
annual_counts.csv supports the 2019–2024 headline and Appendix A.
Run analysis.py before build.py so the report and deck can use the generated results.

The holdout is retrospective. Release dates, record revisions and bank
structure histories require verification for operational use. The exit
sensitivity check uses a reporting-history proxy. Week 4 used an earlier
boosting run; this submission uses the reproducible score from analysis.py.
```
