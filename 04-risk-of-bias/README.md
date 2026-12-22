# Risk-of-bias appraisal

[OpenDocument workbook](risk-of-bias.ods) · [Report characteristics](../03-extraction/reports.csv) · [Repository licence](../LICENSE)

The first author appraised the 24 included reports using the revised JBI instruments. One reviewer performed the assessments without independent duplicate appraisal. Judgements informed the narrative synthesis. No aggregate scores were calculated and no reports were excluded on the basis of these judgements.

## Files and identifiers

The workbook and CSV files present the same appraisal data. The Guide sheet explains the codes and cites the instruments. In CSV files, join `table_1_report_id` to [reports.csv](../03-extraction/reports.csv). The workbook uses ID for this field. Multiple reports can share participants.

| File | Rows | Use |
|---|---:|---|
| [reports.csv](reports.csv) | 24 | Identify the assessed outcome, study design and instrument for each report. |
| [decisions.csv](decisions.csv) | 221 | Find each item judgement, supporting justification and primary source location. |
| [criteria.csv](criteria.csv) | 41 | Match the instrument and item together to find the review’s abbreviated criterion and level or domain. |
| [q7-results.csv](q7-results.csv) | 12 | Interpret selected results for six analytical cross-sectional reports using S14. |

**Codes** Y = Yes, N = No, U = Unclear, NA = Not applicable. Import the judgement columns as text to preserve NA. Empty qualification fields mean no additional footnote was attached. Footnotes for individual decisions appear in the qualification column.

## Coverage

| Supplementary table | Instrument | Reports | Items per report | Decisions |
|---|---|---:|---:|---:|
| S13 | ACS · Analytical cross-sectional | 13 | 8 | 104 |
| S15 | CS · Cohort | 3 | 11 | 33 |
| S16 | RCT · Randomised controlled trial | 3 | 13 | 39 |
| S17 | QE · Quasi-experimental | 5 | 9 | 45 |

Tables S11 and S12 distinguish instrument selection by design from the narrative categories of 16 correlational, four intervention and four other reports. The S14 rows elaborate on ACS Q7 and are separate from the 221 principal judgements. For report 4, the direct analysis received Y and post hoc connectivity received NA. For report 22, the preregistered analyses received Y and exploratory analyses received U.

## Sources and reuse

The authors’ original judgements and explanations are covered by the repository licence. Third-party materials retain their own terms. The short labels are provided to interpret this review. See the original publications for the appraisal instruments.

- [Analytical cross-sectional, Barker et al. (2026)](https://doi.org/10.11124/JBIES-24-00523)
- [Cohort, Barker et al. (2025)](https://doi.org/10.11124/JBIES-24-00103)
- [Randomised controlled trial, Barker et al. (2023)](https://doi.org/10.11124/JBIES-22-00430)
- [Quasi-experimental, Barker et al. (2024)](https://doi.org/10.11124/JBIES-23-00268)
