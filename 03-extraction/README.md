# Data extraction

These CSV files present the review authors’ extraction for 24 reports on shared book reading and neural development. They were prepared from Table 1, Supplementary Tables S3, S4, S11 and S18, and the screening workbook. They represent the included reports and selected results as summarised in the review. Individual participant data and primary articles are excluded.

## Using the files

| File | Rows | Contents |
|---|---:|---|
| [Reports](reports.csv) | 24 | DOI, authors, year, country, sample, ages, design, modality and possible participant overlap |
| [Measures](measures.csv) | 24 | Reading exposures or comparisons, neural measures, regions and socioeconomic context from S4 |
| [Findings](findings.csv) | 227 | Results from S18, including analytical samples, statistical inference and source locations |
| [Notes](notes.csv) | 62 | 22 sample notes from S3, 16 measurement notes from S4 and 24 report-specific notes from S18 |

Join the first three files to the [screening log](../02-screening/screening-log.csv) using `table_1_report_id`. Each included report has one ID. A finding ID such as R03-F02 identifies the second S18 row for report 3. A row may contain several estimates.

In notes.csv, use the table and note ID together. The S18 note ID equals the report ID. For S3 and S4, the fields `s3_note_ids` and `s4_note_ids` list the superscript references attached to each source row, separated by a vertical bar. A blank means no marker was attached. Some notes discuss more than one report.

## Interpretation

- Table 1 supplies sample summaries, child ages and modalities. S3 supplies age statistics and adult participation. Sample sizes can differ between enrolment, completion and individual analyses. Consult the finding and its notes before using a denominator.
- S11 supplies the narrative category and methodological design. The categories comprise 16 correlational, four intervention and four other reports. The year label retains citation suffixes.
- Reports 3, 4, 5, 7 and 20 drew on the CHIP cohort. Reports 6 and 8 likely share an intervention sample. Reports 9 and 18 share a recruitment cohort. Blank cohort fields do not establish independence. Do not sum sample sizes across reports or findings.
- S18 includes selected principal, secondary and exploratory results relevant to the review questions. Measures, adjustments and uncertainty vary. The 227 entries are neither independent effects nor an exhaustive list of analyses.

## Reuse

The review authors’ original materials are available under [CC BY-SA 4.0](../LICENSE). Third-party materials retain their original terms. Please cite the review and the relevant primary reports.
