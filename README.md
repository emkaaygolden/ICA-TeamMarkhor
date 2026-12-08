# TeamMarkhor-ICA

**ICA Research Project | IBA Karachi | Fall 2026**

## Research Question

How does the proportion of out-of-school children aged 10–16 differ across Pakistan's provinces and between rural and urban areas?

## Project Overview

This project uses Pakistan Bureau of Statistics (PBS) HIES 2024–25 data to analyse school attendance among children aged 10–16.

We use Python for data cleaning, analysis, and visualisation.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
TeamMarkhor-ICA/
├── data/
│   ├── raw/
│   └── clean/
├── graphs/
├── notebooks/
│   └── work.ipynb
├── poster/
├── report/
│   └── report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

## Research Workflow

- [x] Data loading and exploration
- [x] Data cleaning
- [x] Dataset merging
- [x] Missing-record investigation
- [x] Filtering children aged 10–16
- [x] Out-of-school classification
- [x] Overall attendance analysis
- [x] Provincial comparison
- [x] Rural–urban comparison
- [x] Province-wise rural–urban analysis
- [x] Graphs and visualisations
- [x] Research poster
- [x] Final findings and presentation

## Analysis Workflow

1. Loaded and inspected the roster and education SPSS files.
2. Merged the files(roster and education) using `Prcode`, `HHNo` and `idc`, then audit unmatched records.
3. Filtered children aged 10–16 and classify attendance status.
4. Calculated weighted out-of-school proportions overall, by province, by region, and by province × region.
5. Created graphs and prepared the research poster.

## Preliminary Findings

| Measure | Weighted OOS proportion |
|---|---:|
| Overall (valid records) | 29.43% |
| Balochistan | 40.12% |
| Sindh | 39.71% |
| Punjab | 25.23% |
| KP | 25.19% |
| Rural | 33.87% |
| Urban | 21.87% |

### Province × Region

| Province | Rural | Urban |
|---|---:|---:|
| Balochistan | 43.66% | 31.62% |
| KP | 26.15% | 19.26% |
| Punjab | 29.85% | 18.15% |
| Sindh | 53.10% | 27.47% |

Rural estimates are higher than urban estimates in all four provinces. Sindh has the largest rural–urban gap (25.63 percentage points). Balochistan has the highest overall provincial estimate, narrowly followed by Sindh.


## Method Notes
- The target-age roster contained 31,198 children; 31,120 had valid individual attendance status.
- There were 78 target-age records without a matched individual education record. These were kept missing, not automatically classified as out of school.
- The current notebook coding treats “Never attended” and “Attended in the past” as out of school, and “Currently attending” as not out of school.
- The reported proportions use the survey `weight` variable. The official OOS definition, appropriate person-level weight, and survey design variables (such as strata and PSU/cluster) must be checked against the HIES documentation before final reporting.
- These are descriptive estimates. Do not claim causation or statistical significance without suitable further analysis.

## Graphs
The notebook saves the following figures in `graphs/`:
- `province_rural_urban.png`
- `provincial_comparison.png`
- `overall_rural_urban.png`
- `overall_school_status_donut.png`
- `rural_urban_gap.png `
- `age_distribution.png`

## TeamMarkhor
- Masroor Karim Golden (Leader)
- Zoya Shahzad (Spokesperson)
- Shabir Didar
- Mosawer Mubejo
