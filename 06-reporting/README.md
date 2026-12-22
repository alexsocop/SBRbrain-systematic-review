# Reporting and statistical verification

*Shared book reading and its neural correlates in early childhood: A systematic review*

## Files

| File | What it contains |
| --- | --- |
| [PRISMA 2020 checklist](prisma-2020-checklist.csv) | Locations in the manuscript and supplementary materials that address each reporting item. |
| [PRISMA flow diagram](prisma-flow-diagram.png) | Figure 1 of the manuscript, showing how records progressed from identification to inclusion. |
| [Statistical verification](statistical-verification.csv) | Selected numerical checks and their limitations, linked to Supplementary Table S18 and its report-specific notes. |

## Study selection

The initial search took place in August 2024. The [search documentation](../01-search/) and [screening records](../02-screening/) cover the update conducted on 7 September 2026.

Of 81 records, 31 were duplicates and two were removed manually before screening. One was outside the scope of shared book reading and one was published in Italian. Of the 48 records screened, 22 were excluded at title and abstract screening. All 26 remaining reports were retrieved and assessed in full. Two were excluded, leaving **24 reports** for narrative synthesis. Some reports share participants.

## Reading the verification file

The CSV contains **99 entries across 16 reports**. Each row addresses one check or documents a calculation that could not be repeated from the available summaries. A finding can have several entries. The row count therefore does not represent the number of independent results or discrepancies.

| `check_status` | Entries | Meaning |
| --- | ---: | --- |
| Summary calculation | 26 | The stated inputs allow a direct calculation, such as obtaining a probability from an F statistic and its degrees of freedom. |
| Sensitivity analysis | 23 | The result depends on an explicit assumption, such as the number of complete observations or the family of tests used for correction. |
| Partial check | 38 | Only part of the analysis could be checked. For example, a probability can be calculated from an earlier review coefficient even when the coefficient cannot be re-estimated. |
| Documented only | 12 | No new calculation was performed. The entry records the earlier review observation and identifies the missing inputs. |

### Tracing a result

1. Match `table_1_report_id` to Table 1 of the manuscript or [reports.csv](../03-extraction/reports.csv). Use `report`, `outcome` and `statistic` to distinguish checks within a report.
2. Match `finding_id` to [findings.csv](../03-extraction/findings.csv). One entry for Hasegawa et al. (2021) has a blank identifier because it concerns artefact-free segments discussed only in the [note following Table S18](../05-supplementary/supplementary-tables.pdf) for report 12.
3. Compare `published_as_extracted` with `recalculated_value`. Read `inputs`, `method` and `interpretation` together. The `source_location` field points to the relevant pages, tables, figures or supporting files.

For example, `R08-F06` concerns the Group × Condition interaction for attention task accuracy in Twait et al. (2019). The extracted result was *p* = .03. The upper-tail probability for *F*(1, 31) = 3.101 is approximately .0881. The printed values disagree, and the summary alone cannot establish which value is correct.

### Limits of the checks

Some inputs come from earlier review calculations using supplementary datasets. This CSV documents the calculations that can be reconstructed from the stated inputs. It contains no participant-level data or original analysis scripts. Rounded inputs can affect the final digits. One-sided and two-sided tests can also yield different conclusions.

Additional Bonferroni and Benjamini–Hochberg adjustments depend on the family of tests specified in each entry. Where the full set of probability values was unavailable, the file identifies conditional results or individual rank calculations. Interpret these alongside the original analyses and the S18 notes.

## Reporting guideline

Page MJ et al. (2021). [The PRISMA 2020 statement: an updated guideline for reporting systematic reviews](https://doi.org/10.1136/bmj.n71). *BMJ*, 372, n71.
