# Merriwell Research: Open Study & Benchmark Datasets

Research bulletins on health and wellness purchases: published prices, lab reports, warranties and terms. Every bulletin ships with its method and downloadable data.

This repository holds every open CSV dataset published on [merriwellresearch.com](https://merriwellresearch.com), one folder per study under `data/<report-slug>/`, matching the tables and charts on [https://merriwellresearch.com/data](https://merriwellresearch.com/data).

- **Studies index:** `reports.csv` (5 published studies)
- **Press data sheets & ready-to-quote lines:** [https://merriwellresearch.com/press](https://merriwellresearch.com/press)
- **Machine-readable summaries:** [https://merriwellresearch.com/llms.txt](https://merriwellresearch.com/llms.txt) and [https://merriwellresearch.com/llms-full.txt](https://merriwellresearch.com/llms-full.txt)
- **Methods:** [https://merriwellresearch.com/methods](https://merriwellresearch.com/methods)

## Load directly in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/rdoyle99/merriwell-datasets/main/data/energy-drink-caffeine-sugar-price/caffeine-per-can.csv")
print(df.head())
```

## Datasets (36 CSV files)

| Study | Title | CSV File | Rows | As of |
| --- | --- | --- | ---: | --- |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/caffeine-per-can.csv`](data/energy-drink-caffeine-sugar-price/caffeine-per-can.csv) | 6 | 2026-09-25 |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/sugar.csv`](data/energy-drink-caffeine-sugar-price/sugar.csv) | 4 | 2026-09-25 |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/price-per-can.csv`](data/energy-drink-caffeine-sugar-price/price-per-can.csv) | 4 | 2026-09-25 |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/price-summary.csv`](data/energy-drink-caffeine-sugar-price/price-summary.csv) | 2 | 2026-09-25 |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/label-and-certification.csv`](data/energy-drink-caffeine-sugar-price/label-and-certification.csv) | 5 | 2026-09-25 |
| Bulletin 05 | [15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can](https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price) | [`data/energy-drink-caffeine-sugar-price/calm-drinks.csv`](data/energy-drink-caffeine-sugar-price/calm-drinks.csv) | 6 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/testing-disclosure.csv`](data/supplement-lab-reports/testing-disclosure.csv) | 5 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/lab-reports-by-category.csv`](data/supplement-lab-reports/lab-reports-by-category.csv) | 4 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/page-and-label-checks.csv`](data/supplement-lab-reports/page-and-label-checks.csv) | 7 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/sport-certification.csv`](data/supplement-lab-reports/sport-certification.csv) | 4 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/patch-label-format.csv`](data/supplement-lab-reports/patch-label-format.csv) | 3 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/price-per-serving.csv`](data/supplement-lab-reports/price-per-serving.csv) | 3 | 2026-09-25 |
| Bulletin 04 | [2 of 24 supplement brands post a lab report for their product](https://merriwellresearch.com/reports/supplement-lab-reports) | [`data/supplement-lab-reports/return-window.csv`](data/supplement-lab-reports/return-window.csv) | 5 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/emf-disclosure.csv`](data/infrared-sauna-warranties-and-emf/emf-disclosure.csv) | 4 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/emf-checks.csv`](data/infrared-sauna-warranties-and-emf/emf-checks.csv) | 3 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/warranty-cabin.csv`](data/infrared-sauna-warranties-and-emf/warranty-cabin.csv) | 6 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/warranty-heaters.csv`](data/infrared-sauna-warranties-and-emf/warranty-heaters.csv) | 7 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/warranty-checks.csv`](data/infrared-sauna-warranties-and-emf/warranty-checks.csv) | 4 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/price-2-person.csv`](data/infrared-sauna-warranties-and-emf/price-2-person.csv) | 4 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/price-checks.csv`](data/infrared-sauna-warranties-and-emf/price-checks.csv) | 3 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/return-window.csv`](data/infrared-sauna-warranties-and-emf/return-window.csv) | 5 | 2026-09-25 |
| Bulletin 03 | [4 of 21 home infrared sauna brands link a lab report behind their EMF figures](https://merriwellresearch.com/reports/infrared-sauna-warranties-and-emf) | [`data/infrared-sauna-warranties-and-emf/return-checks.csv`](data/infrared-sauna-warranties-and-emf/return-checks.csv) | 3 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/tests-posted.csv`](data/peptide-vendor-lab-reports/tests-posted.csv) | 5 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/contamination-tests-per-vendor.csv`](data/peptide-vendor-lab-reports/contamination-tests-per-vendor.csv) | 4 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/report-type.csv`](data/peptide-vendor-lab-reports/report-type.csv) | 4 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/report-checks.csv`](data/peptide-vendor-lab-reports/report-checks.csv) | 3 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/report-mismatches.csv`](data/peptide-vendor-lab-reports/report-mismatches.csv) | 8 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/report-recency.csv`](data/peptide-vendor-lab-reports/report-recency.csv) | 2 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/labs.csv`](data/peptide-vendor-lab-reports/labs.csv) | 8 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/price-5mg-bands.csv`](data/peptide-vendor-lab-reports/price-5mg-bands.csv) | 4 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/price-per-mg-by-tests.csv`](data/peptide-vendor-lab-reports/price-per-mg-by-tests.csv) | 4 | 2026-09-25 |
| Bulletin 02 | [22 of 23 peptide vendors post a purity test for BPC-157, and 3 post a sterility test](https://merriwellresearch.com/reports/peptide-vendor-lab-reports) | [`data/peptide-vendor-lab-reports/vendor-status.csv`](data/peptide-vendor-lab-reports/vendor-status.csv) | 3 | 2026-09-25 |
| Bulletin 01 | [Compounded semaglutide costs $99 to $348 a month at 16 telehealth providers that post prices](https://merriwellresearch.com/reports/glp1-telehealth-prices) | [`data/glp1-telehealth-prices/providers.csv`](data/glp1-telehealth-prices/providers.csv) | 30 | 2026-09-25 |
| Bulletin 01 | [Compounded semaglutide costs $99 to $348 a month at 16 telehealth providers that post prices](https://merriwellresearch.com/reports/glp1-telehealth-prices) | [`data/glp1-telehealth-prices/semaglutide-month-to-month.csv`](data/glp1-telehealth-prices/semaglutide-month-to-month.csv) | 16 | 2026-09-25 |
| Bulletin 01 | [Compounded semaglutide costs $99 to $348 a month at 16 telehealth providers that post prices](https://merriwellresearch.com/reports/glp1-telehealth-prices) | [`data/glp1-telehealth-prices/semaglutide-longest-plan.csv`](data/glp1-telehealth-prices/semaglutide-longest-plan.csv) | 13 | 2026-09-25 |
| Bulletin 01 | [Compounded semaglutide costs $99 to $348 a month at 16 telehealth providers that post prices](https://merriwellresearch.com/reports/glp1-telehealth-prices) | [`data/glp1-telehealth-prices/tirzepatide-month-to-month.csv`](data/glp1-telehealth-prices/tirzepatide-month-to-month.csv) | 14 | 2026-09-25 |

## Citation

Cite the specific study you use and link its URL on https://merriwellresearch.com:

> Merriwell Research (2026). *15 of 22 canned energy drinks have zero sugar, and caffeine runs from 80 mg to 300 mg a can*. https://merriwellresearch.com/reports/energy-drink-caffeine-sugar-price

Machine-readable citation metadata is in `CITATION.cff`.

## License

CC BY 4.0. Credit **Merriwell Research** and link to the study on [https://merriwellresearch.com](https://merriwellresearch.com).
