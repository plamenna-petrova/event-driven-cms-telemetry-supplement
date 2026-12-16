# Supplement: Fault Detection and Classification from Telemetry in an Event-Driven Content Management System

This repository holds the supplementary material of the paper of the same title.

Start with `S0-supplement.md`. It gives an overview of every result and describes the other files.

| File | Content |
|---|---|
| `S0-supplement.md` | Overview: detection under every detector and variant, classification, exploratory analyses, the control series and notes on the campaign |
| `S1-report-all-runs.md` | Full report of the scoring program, all 288 runs |
| `S2-report-without-the-eight-broker-runs.md` | The same report for 280 runs |
| `S3-runs.csv` | One line per run |
| `S4-classification-per-category.md` | Correctly classified runs per category, class and arm |
| `S5-detection-with-intervals.md` | Detection per fault, category and workload, with exact intervals |
| `S6-report-all-runs.json` | Machine-readable report, all 288 runs |
| `S7-report-without-the-eight-broker-runs.json` | Machine-readable report, 280 runs |
| `S8-flagged-rows-over-time.pdf` | Figure: runs with a signal above its limit, by time from the start of the fault |
| `S9-forest-forms.md` | Why the two forms of the waiting-time forest differ (exploratory) |
| `S10-alarm-signals-and-limits.md` | The alarm signals of both telemetry sets with their limits, and the rule for the limit on processor use |

The raw telemetry and the per-row records of the scoring are kept by the author.
