# Operational Performance & Resource Analytics | Power BI

Graduate team project — MEM 6287 Advanced Data Analytics, University of Ottawa, Fall 2026.

## Business problem

How can hospital managers identify opportunities to improve resource utilization and reduce unnecessary waiting while maintaining care quality?

## Project at a glance

| Metric | Value |
|---|---:|
| Hospital encounters | 4,090 |
| Bed days | 12,687 |
| Physicians | 26 |
| Institutions | 2 |
| Average length of stay | 3.1 days |
| Dashboard pages | 5 |

The dataset covers obstetrics discharges from April 2009 to March 2011.

## Dashboard design

The original interactive Power BI report includes five pages:

1. Executive overview — KPI cards, monthly trends, service mix and institution comparison.
2. Physician performance — scorecards, procedure-adjusted length of stay and excess bed days.
3. Physician detail — individual case mix and monthly trends.
4. Clinical planning — waiting times, length-of-stay bands, procedure mix and discharge patterns.
5. Demographics — geographic encounter density and area-level economic indicators.

## Analytical approach

- Power Query: data validation, type conversion, postal-code normalization and feature engineering.
- Data modeling: fiscal calendar linked to discharge dates.
- DAX: KPI measures, procedure-specific expected length of stay, actual-to-expected index and excess bed days.
- Performance benchmarking: restrict physician comparisons to at least 30 encounters.
- Geographic segmentation: compare encounter counts across 95 postal areas.

## Key findings

- Eight physicians accounted for 79% of encounters. Matching expected stays for three physicians with excess bed days could potentially save about 260 bed days over two years; this is a scenario estimate, not realized savings.
- 30% of encounters involved at least one day of pre-procedure waiting. Mean length of stay rose from 2.8 days with no waiting to 6.1 days with four days of waiting. This is descriptive, not causal.
- Fetal monitoring accounted for 27% of bed days.
- Encounter counts per postal area were higher in lower-home-value areas; without population denominators, these are not per-capita utilization rates.

## Portfolio files

- [DAX measures](analytics/measures.dax)
- [Power Query transformations](analytics/power-query.md)
- [Aggregate KPI results](results/summary.csv)
- [Waiting time and length-of-stay results](results/waiting-and-stay.csv)

## Limitations and responsible use

The data are historical and limited to one clinical department. Readmissions, complications and population denominators are unavailable. Procedure adjustment is not comprehensive clinical risk adjustment. Shorter stays cannot be assumed to indicate better care. Recommendations require further validation.

This public portfolio is an anonymized documentation and code excerpt. The original PBIX, patient-level dataset, physician names and student identifiers are intentionally excluded. The excerpts are not a standalone executable dashboard.

## Authors

Ahmed Elsheikh, Michelle Nijjar, Ala'A Ahmad Alsatari, Natalia Levkevitch — collaborative course project. No sole authorship or unverified individual contribution is claimed.

## References

- [Microsoft Power BI documentation](https://learn.microsoft.com/power-bi/)
- MEM 6287 course project brief and healthcare dataset (2026).
