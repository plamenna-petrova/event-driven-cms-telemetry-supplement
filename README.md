# Supplement: Fault Detection and Classification from Telemetry in an Event-Driven Content Management System

This repository holds the supplementary material of the paper of the same title by P. Petrova. The files are in the folder [`supplement`](supplement). This page describes the study in brief, the content of the folder and how to read it.

## The study

The paper examines what telemetry on application state adds to conventional telemetry when faults are injected into an event-driven content management system built on the outbox and saga patterns. The system consists of six services and runs on a three-node Kubernetes cluster.

Three sets of alarm signals, called arms, are scored on the same recordings.

| Arm | Alarm signals | Source |
|---|---|---|
| Conventional telemetry | 25 | Requests at the API gateway, the message broker and its queues, flow balances and node resources |
| Reliability telemetry alone | 22 | Instrumentation of the outbox, the inbox, the saga and the publication state, with a canary and a write probe |
| Extension | 47 | Both sets together |

The campaign covers twelve conditions: ten faults, a traffic burst and fault-free operation. Each condition runs at two workloads in twelve randomised blocks, which gives 288 runs. Detection uses threshold rules and Isolation Forest. Classification uses Random Forest. Every result is obtained with one block held out in turn.

## Content of the folder

Start with [`S0-supplement.md`](supplement/S0-supplement.md). It gives an overview of every result and describes the other files.

| File | Content |
|---|---|
| [`S0-supplement.md`](supplement/S0-supplement.md) | Overview: detection under every detector and variant, classification, exploratory analyses, the control series and notes on the campaign |
| [`S1-report-all-runs.md`](supplement/S1-report-all-runs.md) | Full report of the scoring program, all 288 runs |
| [`S2-report-without-the-eight-broker-runs.md`](supplement/S2-report-without-the-eight-broker-runs.md) | The same report for 280 runs |
| [`S3-runs.csv`](supplement/S3-runs.csv) | One line per run |
| [`S4-classification-per-category.md`](supplement/S4-classification-per-category.md) | Correctly classified runs per category, class and arm |
| [`S5-detection-with-intervals.md`](supplement/S5-detection-with-intervals.md) | Detection per fault, category and workload, with exact intervals |
| [`S6-report-all-runs.json`](supplement/S6-report-all-runs.json) | Machine-readable report, all 288 runs |
| [`S7-report-without-the-eight-broker-runs.json`](supplement/S7-report-without-the-eight-broker-runs.json) | Machine-readable report, 280 runs |
| [`S8-flagged-rows-over-time.pdf`](supplement/S8-flagged-rows-over-time.pdf) | Figure: runs with a signal above its limit, by time from the start of the fault |
| [`S9-forest-forms.md`](supplement/S9-forest-forms.md) | Why the two forms of the waiting-time forest differ (exploratory) |
| [`S10-alarm-signals-and-limits.md`](supplement/S10-alarm-signals-and-limits.md) | The alarm signals of both telemetry sets with their limits, and the rule for the limit on processor use |

## How to read the files

- Counts are runs. "Both loads" joins the two workloads.
- Results come from the scoring program that was fixed before any campaign telemetry was read. Parts marked *exploratory* were added once the results were known and are descriptive.
- S1 and S6 hold the same report, as text and in machine-readable form. S2 and S7 repeat it without the eight broker runs that ended with a read-model disagreement.
- S6 and S7 are about 5 MB each. If the browser does not display them, they can be downloaded.

## Integrity of the files

S0 lists the SHA-256 value of each of the other files. The files are stored byte for byte, so these values hold for a download.

## Not included

The raw telemetry and the per-row records of the scoring are kept by the author.
