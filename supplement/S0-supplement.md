# Supplement to "Fault Detection and Classification from Telemetry in an Event-Driven Content Management System"

Everything below is computed from the 288 runs of the campaign by the scoring program that was fixed before any campaign telemetry was read, except the parts marked *exploratory*, which were added once the results were known and are descriptive. Counts are runs, and "both loads" joins the two workloads.

## Files

| File | Content | SHA-256 |
|---|---|---|
| `S1-report-all-runs.md` | Full report of the scoring program, all 288 runs: every fault, workload, arm, detector and variant, with delays, false alarms, bursts, the chance reference, the classifiers and detect-then-classify | `ab130c28de4ba5bb…` |
| `S2-report-without-the-eight-broker-runs.md` | The same report without the eight broker runs that ended with a read-model disagreement (280 runs) | `24a95a884dbecacf…` |
| `S3-runs.csv` | One line per run: publications offered, succeeded and dropped at the concurrency limit, time from the injection request to the onset, time the fault was in place, read-model agreement | `f193a11d97cbe315…` |
| `S4-classification-per-category.md` | Correctly classified runs per category, class and arm, with the onset known and starting from an alarm, as a tabulation of the scoring program's report (S6), with nothing computed anew | `ab9698df751db034…` |
| `S5-detection-with-intervals.md` | Detection per fault, category and workload under every detector and variant, with exact intervals of the proportions, the runs the extension adds and loses against each part, alarms in the armed interval and after the detection window, false alarms with exact intervals, and bursts | `4a134759a5def822…` |
| `S6-report-all-runs.json` | Machine-readable report of the scoring program, all 288 runs: everything in S1 and S5, and also the results per rotation, the fill counts of forests and classifiers and the runs behind every count | `ecf7213aae7a083e…` |
| `S7-report-without-the-eight-broker-runs.json` | The same for the 280 runs | `3a182774584b8914…` |
| `S8-flagged-rows-over-time.pdf` | Figure: for each fault, the runs (of 24) in which a signal of conventional telemetry or of the extension exceeded its limit, by time from the start of the fault (threshold rules, exploratory) | `88c6f0d5e984e8ee…` |
| `S9-forest-forms.md` | Why the two forms of the waiting-time forest differ: detection by this forest alone under thirteen variants of the fit, the limit and the signals read, and the effect of a raised value inserted into fault-free rows (exploratory, added after the scoring) | `2763bfff20612a28…` |
| `S10-alarm-signals-and-limits.md` | The 25 and 22 alarm signals of the two telemetry sets with the limit of each in every fit, the fits in which a flow balance has a limit of 1, the rule and the values of the limit on processor use per node, and the hash of the dated rules file | `5abbedbe4b9ad1cf…` |

## Runs

All 288 planned runs were completed, valid and scored, and none was invalid. Fault-free time: 21.61 h, of which 11.61 h in the 24 fault-free runs and 10.00 h before the onset in the fault and burst runs. The first analysed row of a run ends 60 s after the start of its load. Runs closed with a read-model disagreement: 8 (b12-s07, b03-s14, b04-s14, b05-s18, b07-s11, b08-s12, b09-s02, b10-s02), all with the broker fault. Runs with publications dropped at the load generator's concurrency limit: 10 (1 to 8 publications each). Missing rows: none.

## Detection under every detector and variant (both loads)

Forests: median over the 20 configurations [smallest-largest].

| Detector | Arm | Four outbox faults | Item-level | Component-level |
|---|---|---|---|---|
| thresholds | conventional | 0 of 96 | 48 of 144 | 81 of 96 |
| thresholds | reliability alone | 96 of 96 | 144 of 144 | 48 of 96 |
| thresholds | extension | 96 of 96 | 144 of 144 | 81 of 96 |
| thresholds, node CPU limit variant | conventional | 76 of 96 | 122 of 144 | 94 of 96 |
| thresholds, node CPU limit variant | reliability alone | 96 of 96 | 144 of 144 | 48 of 96 |
| thresholds, node CPU limit variant | extension | 93 of 96 | 139 of 144 | 94 of 96 |
| thresholds, flow balance variant | conventional | 0 of 96 | 48 of 144 | 82 of 96 |
| thresholds, flow balance variant | reliability alone | 96 of 96 | 144 of 144 | 48 of 96 |
| thresholds, flow balance variant | extension | 96 of 96 | 144 of 144 | 82 of 96 |
| forest, two-largest | conventional | 53 [35-61] of 96 | 83 [66-96] of 144 | 94 [93-95] of 96 |
| forest, two-largest | reliability alone | 96 [96-96] of 96 | 144 [144-144] of 144 | 49 [48-49] of 96 |
| forest, two-largest | extension | 95 [93-96] of 96 | 141 [139-142] of 144 | 94 [93-95] of 96 |
| forest, two-largest | extension without counts | 95 [93-96] of 96 | 130 [125-135] of 144 | 94 [93-95] of 96 |
| forest, plain | conventional | 53 [35-61] of 96 | 83 [66-96] of 144 | 94 [93-95] of 96 |
| forest, plain | reliability alone | 68 [64-72] of 96 | 104 [98-110] of 144 | 48 [48-48] of 96 |
| forest, plain | extension | 87 [79-90] of 96 | 132.5 [124-136] of 144 | 94 [94-95] of 96 |
| forest, plain | extension without counts | 86 [77-90] of 96 | 120.5 [110-129] of 144 | 94 [93-95] of 96 |
| forest, two-largest, not scored | conventional | 52.5 [36-61] of 96 | 85 [64-94] of 144 | 94 [93-95] of 96 |
| forest, two-largest, not scored | reliability alone | 96 [96-96] of 96 | 144 [144-144] of 144 | 49 [48-49] of 96 |
| forest, two-largest, not scored | extension | 95 [93-96] of 96 | 141 [139-142] of 144 | 94 [93-95] of 96 |
| forest, plain, not scored | conventional | 52.5 [36-61] of 96 | 85 [64-94] of 144 | 94 [93-95] of 96 |
| forest, plain, not scored | reliability alone | 68 [66-72] of 96 | 104.5 [99-111] of 144 | 48 [48-48] of 96 |
| forest, plain, not scored | extension | 87 [80-90] of 96 | 132.5 [125-136] of 144 | 94 [94-95] of 96 |
| single forest, two-largest | conventional | 1 [0-1] of 96 | 1 [0-1] of 144 | 21.5 [10-32] of 96 |
| single forest, two-largest | reliability alone | 96 [96-96] of 96 | 144 [144-144] of 144 | 49 [48-49] of 96 |
| single forest, two-largest | extension | 1.5 [1-2] of 96 | 1.5 [1-2] of 144 | 37.5 [26-48] of 96 |
| single forest, plain | conventional | 1 [0-1] of 96 | 1 [0-1] of 144 | 21.5 [10-32] of 96 |
| single forest, plain | reliability alone | 65 [63-71] of 96 | 77 [71-84] of 144 | 48 [47-48] of 96 |
| single forest, plain | extension | 2 [1-3] of 96 | 2 [1-3] of 144 | 40 [29-45] of 96 |
| forest, two-largest, own two rows | conventional | 52.5 [35-61] of 96 | 83 [66-96] of 144 | 94 [93-95] of 96 |
| forest, two-largest, own two rows | reliability alone | 96 [96-96] of 96 | 144 [144-144] of 144 | 49 [48-49] of 96 |
| forest, two-largest, own two rows | extension | 95 [93-96] of 96 | 141 [139-142] of 144 | 94 [93-95] of 96 |
| forest, plain, own two rows | conventional | 52.5 [35-61] of 96 | 83 [66-96] of 144 | 94 [93-95] of 96 |
| forest, plain, own two rows | reliability alone | 68 [64-72] of 96 | 104 [98-110] of 144 | 48 [48-48] of 96 |
| forest, plain, own two rows | extension | 87 [79-90] of 96 | 132.5 [124-136] of 144 | 94 [94-95] of 96 |

## The same without the eight broker runs

| Detector | Arm | Four outbox faults | Item-level | Component-level |
|---|---|---|---|---|
| thresholds | conventional | 0 of 96 | 48 of 144 | 73 of 88 |
| thresholds | reliability alone | 96 of 96 | 144 of 144 | 40 of 88 |
| thresholds | extension | 96 of 96 | 144 of 144 | 73 of 88 |
| forest, two-largest | conventional | 51.5 [33-62] of 96 | 83 [65-94] of 144 | 86 [85-87] of 88 |
| forest, two-largest | reliability alone | 96 [96-96] of 96 | 144 [144-144] of 144 | 41 [41-41] of 88 |
| forest, two-largest | extension | 95 [93-96] of 96 | 141 [139-142] of 144 | 86 [84-87] of 88 |
| forest, plain | conventional | 51.5 [33-62] of 96 | 83 [65-94] of 144 | 86 [85-87] of 88 |
| forest, plain | reliability alone | 67 [64-71] of 96 | 100 [95-106] of 144 | 40 [40-40] of 88 |
| forest, plain | extension | 87 [77-90] of 96 | 132 [120-135] of 144 | 86 [85-87] of 88 |

## Classification (macro-F1 over eleven classes, mean of five seeds, L1 / L2)

| Classifier | L1 | L2 |
|---|---|---|
| conventional, 30 s | 0.795 | 0.741 |
| conventional, 60 s | 0.783 | 0.731 |
| conventional, 60 s, burst class | 0.767 | 0.742 |
| conventional, 60 s, zero fill | 0.783 | 0.731 |
| conventional, single target (variant), 60 s | 0.780 | 0.742 |
| extension, 30 s | 0.989 | 0.986 |
| extension, 60 s | 0.998 | 0.998 |
| extension, 60 s, burst class | 0.996 | 0.992 |
| extension, 60 s, zero fill | 0.998 | 0.998 |
| reliability alone, 30 s | 0.801 | 0.849 |
| reliability alone, 60 s | 0.893 | 0.941 |
| reliability alone, 60 s, burst class | 0.889 | 0.929 |
| reliability alone, 60 s, zero fill | 0.893 | 0.941 |
| detect, then classify: conventional | 0.512 | 0.536 |
| detect, then classify: reliability alone | 0.773 | 0.745 |
| detect, then classify: extension | 0.915 | 0.936 |

## Forests alone (fault runs detected of 240, median over the configurations)

| Forest | Detected | False alarms |
|---|---|---|
| conventional indicators, plain | 89 | 0 |
| conventional resources, plain | 143.5 | 6 |
| conventional volume, plain | 5 | 5.5 |
| event counts, plain | 120 | 0 |
| waiting times, plain | 102.5 | 1 |
| waiting times, two-largest | 169 | 3 |

Forest fits: 8160, none unfitted. Share of fit rows inside a fault: median 0.102. Share ending at or after an onset: median 0.645.

## Cost of the added telemetry (exploratory)

Counted in the raw Prometheus exports of the 288 runs, over the metrics that the study recorded. Conventional telemetry: 19 metrics, 1479 time series (median, 1410 to 1501). Reliability telemetry: 51 metrics, 366 time series (366 to 366), that is 25% more series. Histogram buckets account for 1072 and 204 of them. Not measured: the size of a scrape in bytes, the series that the exporters emit and the study did not record (the conventional exporters emit many more), and the processor time of the instrumentation.

| Metric | Series (median per run) | Set |
|---|---|---|
| broker_ready | 24 | conventional |
| broker_unacked | 24 | conventional |
| canary_last_return_age | 1 | reliability |
| canary_lost | 1 | reliability |
| canary_oldest_age | 1 | reliability |
| canary_round_trip_buckets | 13 | reliability |
| canary_round_trip_count | 1 | reliability |
| canary_round_trip_sum | 1 | reliability |
| canary_send_failures | 1 | reliability |
| consumer_duration_buckets | 352 | conventional |
| consumer_duration_count | 22 | conventional |
| consumer_duration_sum | 22 | conventional |
| container_cpu | 23 | conventional |
| container_memory | 23 | conventional |
| dispatch_lag_buckets | 39 | reliability |
| dispatch_lag_count | 3 | reliability |
| dispatch_lag_sum | 3 | reliability |
| duplicates | 8 | reliability |
| editorial_publishing_oldest_age | 1 | reliability |
| editorial_publishing_open | 1 | reliability |
| editorial_scheduled_overdue | 1 | reliability |
| event_age_buckets | 104 | reliability |
| event_age_count | 8 | reliability |
| event_age_sum | 8 | reliability |
| http_active | 12 | conventional |
| http_duration_buckets | 720 | conventional |
| http_duration_count | 48 | conventional |
| http_duration_sum | 48 | conventional |
| inbox_quarantined | 16 | reliability |
| inbox_rejected | 16 | reliability |
| last_handled_age | 8 | reliability |
| messaging_consumed | 8 | conventional |
| messaging_dead_letters | 8 | conventional |
| messaging_published | 17 | conventional |
| messaging_retries | 8 | conventional |
| node_cpu | 96 | conventional |
| node_memory_available | 3 | conventional |
| outbox_deadline_exceeded | 6 | reliability |
| outbox_oldest_age | 5 | reliability |
| outbox_oldest_failing_age | 5 | reliability |
| outbox_overdue | 5 | reliability |
| outbox_pending | 5 | reliability |
| outbox_publish_failures | 5 | conventional |
| outbox_redispatch | 5 | reliability |
| outbox_sampling_failures | 6 | reliability |
| outbox_sampling_success | 6 | reliability |
| outbox_sampling_timestamp | 6 | reliability |
| outbox_skips | 5 | reliability |
| saga_duration_buckets | 26 | reliability |
| saga_duration_count | 2 | reliability |
| saga_duration_missing_start | 1 | reliability |
| saga_duration_sum | 2 | reliability |
| saga_ignored | 7 | reliability |
| saga_last_completion_age | 1 | reliability |
| saga_late | 1 | reliability |
| saga_oldest_age | 1 | reliability |
| saga_open | 1 | reliability |
| saga_open_awaiting | 1 | reliability |
| saga_open_compensation | 1 | reliability |
| saga_overdue | 1 | reliability |
| saga_sampling_failures | 1 | reliability |
| saga_sampling_success | 1 | reliability |
| saga_sampling_timestamp | 1 | reliability |
| saga_validation_timeout | 1 | reliability |
| target_up | 16 | conventional |
| write_probe_duration_buckets | 22 | reliability |
| write_probe_duration_count | 2 | reliability |
| write_probe_duration_sum | 2 | reliability |
| write_probe_failures | 1 | reliability |
| write_probe_last_success_age | 1 | reliability |

## Signals flagged at the detecting alarm (exploratory)

Threshold rules, primary limits. For each fault and arm: the runs detected within 60 s (of 24) and, for each signal, the number of those runs in which it was flagged in the rows that opened the alarm. Computed for conventional telemetry and for reliability telemetry alone. No subset of signals was scored as a detector of its own.

| Fault | Arm | Detected | Signals flagged (runs) |
|---|---|---|---|
| broker-unavailable | conventional | 24 | target down (0/1): 24, outbox publish failures: 23 |
| content-db-lock | conventional | 24 | request failures: 24, request duration (s): 23 |
| media-pod-replacement | conventional | 9 | request failures: 9, target down (0/1): 6 |
| content-media-packet-drop | conventional | 24 | request failures: 24, request duration (s): 10 |
| held-reply | conventional | 0 | - |
| single-lost-reply | conventional | 0 | - |
| held-outcome | conventional | 0 | - |
| single-lost-outcome | conventional | 0 | - |
| consumer-held-request | conventional | 24 | sustained queue depth: 24 |
| malformed-message | conventional | 24 | retries: 24, dead letters: 6 |
| broker-unavailable | reliability alone | 24 | outbox redispatches: 24, canary oldest outstanding age (s): 15, content outbox oldest age (s): 11, saga outbox oldest age (s): 2, editorial publishing oldest age (s): 2 |
| content-db-lock | reliability alone | 24 | write probe failures: 24, write probe last success age (s): 15 |
| media-pod-replacement | reliability alone | 0 | - |
| content-media-packet-drop | reliability alone | 0 | - |
| held-reply | reliability alone | 24 | media outbox oldest age (s): 24, saga oldest open age (s): 24, editorial publishing oldest age (s): 24, media outbox deadline overruns: 19 |
| single-lost-reply | reliability alone | 24 | saga oldest open age (s): 24, editorial publishing oldest age (s): 24 |
| held-outcome | reliability alone | 24 | saga outbox oldest age (s): 24, editorial publishing oldest age (s): 23, saga outbox deadline overruns: 21, event age: content outcomes (s): 1 |
| single-lost-outcome | reliability alone | 24 | editorial publishing oldest age (s): 24 |
| consumer-held-request | reliability alone | 24 | saga oldest open age (s): 24, editorial publishing oldest age (s): 24 |
| malformed-message | reliability alone | 24 | inbox quarantined (malformed): 24 |

## Exploratory analyses (descriptive, changing no rule)

Detection of the 96 outbox faults for detection windows of 30, 45, 60, 90, 120 s (runs detected, for forests the median over the configurations). The window of the study is 60 s. The figure S8 shows the course over time behind these counts.

| Detector | Arm | 30 s | 45 s | 60 s | 90 s | 120 s |
|---|---|---|---|---|---|---|
| thresholds | conventional | 0 | 0 | 0 | 24 | 24 |
| thresholds | reliability alone | 96 | 96 | 96 | 96 | 96 |
| thresholds | extension | 96 | 96 | 96 | 96 | 96 |
| thresholds, node CPU limit variant | conventional | 76 | 76 | 76 | 77 | 77 |
| thresholds, node CPU limit variant | reliability alone | 96 | 96 | 96 | 96 | 96 |
| thresholds, node CPU limit variant | extension | 93 | 93 | 93 | 93 | 93 |
| forest, two-largest | conventional | 52.5 | 53 | 53 | 53.5 | 53.5 |
| forest, two-largest | reliability alone | 96 | 96 | 96 | 96 | 96 |
| forest, two-largest | extension | 95 | 95 | 95 | 95 | 95 |
| forest, plain | conventional | 52.5 | 53 | 53 | 53.5 | 53.5 |
| forest, plain | reliability alone | 52 | 61 | 68 | 72 | 72 |
| forest, plain | extension | 82.5 | 86 | 87 | 87.5 | 87.5 |

Conventional classifier (onset known, 60 s) refitted with and without its three features of node processor use, as means over the five seeds.

| Workload | Features | Macro-F1 | Outbox faults named correctly (of 48) | Outbox faults named fault-free (of 48) | Fault-free named correctly (of 12) |
|---|---|---|---|---|---|
| L1 | all 37 (37) | 0.783 | 20 | 1 | 12 |
| L1 | without node CPU (34) | 0.579 | 12.2 | 9.6 | 3.8 |
| L1 | node CPU alone (3) | 0.638 | 20 | 0 | 5 |
| L2 | all 37 (37) | 0.731 | 16.6 | 1.4 | 10.6 |
| L2 | without node CPU (34) | 0.589 | 14.2 | 9.6 | 3.8 |
| L2 | node CPU alone (3) | 0.610 | 13.2 | 0 | 6.8 |

Classifier of the extension (onset known, 60 s) refitted without the same three features, by the same method, as means over the five seeds (analysis of 16 December). The fit with all 69 features reproduced the stored labels of every run.

| Workload | Features | Macro-F1 | Outbox faults correct (of 48) | Item-level faults correct (of 72) | Component-level faults correct (of 48) | Fault-free correct (of 12) |
|---|---|---|---|---|---|---|
| L1 | all 69 (69) | 0.998 | 47.8 | 71.8 | 48 | 12 |
| L1 | without node CPU (66) | 0.981 | 47 | 71 | 46.4 | 12 |
| L2 | all 69 (69) | 0.998 | 47.8 | 71.8 | 48 | 12 |
| L2 | without node CPU (66) | 0.983 | 47.2 | 71.2 | 47.6 | 11 |

Counts of pending records as a detector. The campaign keeps the number of pending records of each outbox as a classifier feature and not as an alarm signal. Here the counts of the three outboxes on the publication path are scored as threshold signals of their own, under the rule for counts (the larger of the fault-free maximum and Q3 + 3 IQR, plus 1), with the same rotations, alarm rule and detection windows. Runs with an alarm that opens within the window, of 24 per fault:

| Fault | 30 s | 45 s | 60 s | 90 s | 120 s |
|---|---|---|---|---|---|
| Broker unavailable | 14 | 22 | 24 | 24 | 24 |
| Content database lock | 0 | 0 | 0 | 0 | 0 |
| Media pod replacement | 0 | 0 | 0 | 0 | 0 |
| Packet drop | 0 | 0 | 1 | 1 | 1 |
| Consumer-held request | 0 | 0 | 0 | 0 | 0 |
| Held reply | 0 | 0 | 0 | 0 | 0 |
| Single lost reply | 0 | 0 | 0 | 0 | 0 |
| Held outcome | 0 | 0 | 0 | 0 | 0 |
| Single lost outcome | 0 | 0 | 0 | 0 | 0 |
| Malformed message | 0 | 0 | 0 | 0 | 0 |
| **The four outbox faults (of 96)** | **0** | **0** | **0** | **0** | **0** |

Alarms in fault-free time: 0. Bursts with an alarm: 0 of 24. Largest count in fault-free operation (lower, higher workload): Content's outbox 13 and 18, Media's 3 and 3, the saga's 3 and 4. One held record therefore stays within the range of normal traffic, and no count rises for a lost record, which has left the outbox. The held record is visible in how often the count is above zero and in the age of the oldest record, not in the level of the count.

The same under other choices (outbox faults detected within 60 s, of 96, and alarms in fault-free time):

| Reading of the count in a row | Margin | Three outboxes | With open sagas and open publications |
|---|---|---|---|
| latest | +1 | 0 (0) | 0 (0) |
| latest | +0 | 0 (0) | 0 (0) |
| minimum | +1 | 0 (0) | 0 (0) |
| minimum | +0 | 1 (0) | 64 (0) |
| mean | +1 | 0 (0) | 0 (0) |
| mean | +0 | 5 (1) | 52 (2) |
| maximum | +1 | 0 (0) | 0 (0) |
| maximum | +0 | 0 (0) | 2 (0) |

The campaign reads the latest value with a margin of 1. The counts of the outboxes detect at most 5 of the 96 under any of these choices. Without the margin, the numbers of open sagas and open publications, read as the minimum over a row, add detections, 64 of the 96 in all (held reply 21, single lost reply 24, held outcome 7, single lost outcome 12): an open saga or publication is a waiting item of the kind whose age the waiting times measure, not a count of outbox records. The figures of this analysis were recomputed by an independent reader with a script of their own. This concerns the number of pending records only. A counter that joins outbox and handling records by message identifier is a different measurement and was not scored on the cluster.


Further descriptive observations:

- Processor use of the producing service's database through the phases of an item-level fault, and in the interval between the injection request and the onset (28 of 120 runs with 10 s or more): the rise precedes the fault and mostly ends when the controller's verification queries end. The campaign itself does not separate the armed injection point from the queries. The control series below repeats the queries without an injection.
- Forests without the group on node resources (primary form only): conventional 0.5 of 96 outbox faults, 18 of 144 item-level, 72 of 96 component-level, 5.5 false alarms. Extension: 96 of 96, 144 of 144, 73 of 96, 9.5 false alarms (medians over the configurations).
- Media pod replacement under thresholds: 9 of 24 detected. In 5 of the 15 others one row was flagged, in 10 none. With the narrower limit on node processor use 22 of 24, through the restarting container.
- The four false alarms of the conventional thresholds are surges of consumed messages: three 75 to 140 s after the start of the load, one in a fault-free run at 1650 s.
- Detect-then-classify: the loss against classification with the onset known lies in the Media pod replacements that raised no alarm. 143 of 144 item-level runs are classified correctly (S4).
- The two forms of the waiting-time forest (S9): the plain form flags a row only when several waiting times are raised together, and a single lost outcome raises one. Both forms detect fewer faults when fitted on fault-free runs only.
- Also descriptive: the cost of the added telemetry, given above, and the data behind Figs. 2 to 4 of the paper and behind the figure S8.

## Control series for the verification queries (exploratory)

To verify that a record is held, the experiment controller queries the outbox table of the producing service's database. In 8 further fault-free runs (four per workload) these queries were repeated with nothing injected: 6 episodes per run, 240 s apart, alternately on the databases of Media and of the saga, each of five queries 2 s apart and two more 45 s later. 48 of 48 episodes were completed. The runs were scored as tested runs of each of the 12 rotations of their workload, with the limits and forests of that rotation, so that no control run enters a limit or a fit. An episode counts when an alarm of the arm opens within 60 s of its start. The quiet interval is the 60 s that begin 150 s after the start. Figures are medians over the rotations, with the range where it is not a single value. The series was run after the scoring of the campaign and changes no rule or figure of it.

| Detector | Arm | Episodes with an alarm (of 48) | L1 (of 24) | L2 (of 24) | Media database (of 24) | Saga database (of 24) | Quiet intervals with an alarm (of 48) |
|---|---|---|---|---|---|---|---|
| thresholds | conventional | 2 | 0 | 2 | 1 | 1 | 0 |
| thresholds | reliability alone | 0 | 0 | 0 | 0 | 0 | 0 |
| thresholds | extension | 2 | 0 | 2 | 1 | 1 | 0 |
| thresholds, node CPU limit variant | conventional | 47 | 24 | 23 | 23 | 24 | 0 |
| thresholds, node CPU limit variant | reliability alone | 0 | 0 | 0 | 0 | 0 | 0 |
| thresholds, node CPU limit variant | extension | 47 | 24 | 23 | 23 | 24 | 0 |
| forest, two-largest | conventional | 21.75 (19 to 26) | 16 (13.5 to 18) | 6 (5 to 8.5) | 12.5 (11 to 14) | 9 (8 to 12.5) | 0 |
| forest, two-largest | reliability alone | 0 | 0 | 0 | 0 | 0 | 0 |
| forest, two-largest | extension | 22 (19.5 to 27) | 16 (13.5 to 18) | 6 (5.5 to 8.5) | 13 (11 to 14) | 9 (8 to 12.5) | 0 |
| forest, plain | conventional | 21.75 (19 to 26) | 16 (13.5 to 18) | 6 (5 to 8.5) | 12.5 (11 to 14) | 9 (8 to 12.5) | 0 |
| forest, plain | reliability alone | 0 | 0 | 0 | 0 | 0 | 0 |
| forest, plain | extension | 21.75 (19 to 26) | 16 (13.5 to 18) | 6 (5 to 8.5) | 12.5 (11 to 14) | 9 (8 to 12.5) | 0 |

Conventional telemetry under the narrower limit on node processor use, per control run (episodes with an alarm, of 6): run 1 (L1) 6, run 2 (L1) 6, run 3 (L2) 5, run 4 (L2) 6, run 5 (L1) 6, run 6 (L1) 6, run 7 (L2) 6, run 8 (L2) 6. No episode began with an alarm already open. Exact 95% interval of 47 of 48: 0.889 to 0.999. It treats the episodes as independent, although six share a run.

Signals flagged at these alarms (of 576 pairs of episode and rotation): processor use of the third node: 564, consumed: saga events surge: 24, consumed: content outcomes surge: 24, consumed: media validation surge: 12, processor use of the first node: 1. The third node hosts both queried databases.

Processor use of the queried database during the five queries, against the 140 s before: higher in 48 of 48 episodes, by 50.6 millicores on average (median 47.3, 26.2 to 81.8).

Without the queries: the 24 fault-free runs of the campaign, each scored in its own rotation under the same limit and arm, at the same six times of the run: 0 of 144 intervals with an alarm (4 alarms in the 11.6 h of these runs).

Margin: the processor use of the third node, on two consecutive rows, reached 0.99 to 1.23 times the limit in the episodes (median 1.07) and 0.77 to 0.95 times in the quiet intervals. With the limit raised by 2, 5 and 10 per cent, 44 (43 to 44), 35 (35 to 36) and 14 (14 to 15) of 48 episodes exceed it on that signal. The count therefore belongs to this limit and to five queries.

The campaign beside it: the 48 runs of the two held-record faults, conventional telemetry under the same limit, an alarm opening within 60 s of the injection request, by the number of queries the controller made until it saw the record held.

| Queries | Runs | With an alarm | L1 | L2 |
|---|---|---|---|---|
| 2 or 3 | 13 | 2 | 1 of 2 | 1 of 11 |
| 4 | 13 | 9 | 5 of 6 | 4 of 7 |
| 5 | 2 | 2 | 1 of 1 | 1 of 1 |
| 6 or more | 20 | 20 | 15 of 15 | 5 of 5 |
| all | 48 | 33 | 22 of 24 | 11 of 24 |

Counted from the onset, as in the study, 31 of these 48 runs are detected. The control series, with five queries per episode, corresponds to the runs with five or more queries. It does not test what two to four queries do, nor the two lost-record faults, whose verification issues further queries.

## Notes on the campaign and its reports

- Eight broker runs closed with a read-model disagreement. Every result is given with them (S1, S6) and without them (S2, S7). The rules and settings are the same in both. The limits of the thresholds, which come from fault-free runs, are unchanged, whereas the forests and classifiers of the second report are fitted without those eight runs.
- The flow balance variant lets a flow balance whose fault-free maximum is 1 flag on a complete shortfall in two consecutive rows. It was fixed before the campaign telemetry was read and is given beside the primary figures.
- S1, S2, S6 and S7 are the reports of the scoring program with the labels of two variants shortened and, in S1 and S2, the separators between figures written as commas or strokes. One section, which repeats figures given elsewhere in the same report, is omitted.

## Not in this supplement

- The size of a scrape in bytes and the processor time of the instrumentation (not measured).
- Tables of the per-cell fill counts of the forests and classifiers and of the results per rotation: these are in the machine-readable reports S6 and S7 only.
- The list of recorded signals that belong to no alarm set. The alarm signals themselves are in S10.
- The raw telemetry and the per-row records of the scoring (about 25 MB), which are kept by the author.
- A tracing baseline.
