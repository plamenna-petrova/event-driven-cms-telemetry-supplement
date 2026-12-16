# S9. Why the two forms of the waiting-time forest differ (exploratory)

This analysis was made after the scoring and changes no rule. It concerns the waiting-time forest alone, without the forest on event counts that reliability telemetry also has, so its counts differ slightly from those of S0 and S5. The malformed message, the Media pod replacement and the packet drop, which this forest does not detect in either form, are left out of the tables.

Forests were fitted anew with the modules of the study: 5280 fits, twelve folds per workload and 20 configurations per fold. For the two forms as scored, the flags of every tested run were compared with the records of the scoring: identical in 960 of 960 fits. A fault counts as detected when an alarm of this forest opens within 60 s of the onset, under the alarm rule of the study.

## Detection by variant

Runs detected of 24 per fault and of 96 for the four outbox faults, both workloads: median over the 20 configurations, with the range in parentheses. The last column counts alarms that open in a fault-free run or before the scheduled onset, which approximates the false alarms of the study.

| Variant | Held reply | Single lost reply | Held outcome | Single lost outcome | Consumer-held request | Broker unavailable | Content database lock | Four outbox faults | Alarms in fault-free time |
|---|---|---|---|---|---|---|---|---|---|
| Two-largest, as scored | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 96 (96 to 96) | 3 (2 to 6) |
| Plain, as scored | 24 (24 to 24) | 20 (16 to 24) | 18 (15 to 20) | 0 (0 to 0) | 12 (10 to 14) | 24 (24 to 24) | 4 (3 to 6) | 62.5 (56 to 67) | 1 (0 to 2) |
| Two-largest, limit at the 99th percentile | 24 (24 to 24) | 23 (23 to 23) | 24 (23 to 24) | 23 (23 to 24) | 24 (24 to 24) | 24 (23 to 24) | 24 (24 to 24) | 94 (93 to 95) | 27 (18 to 45) |
| Plain, limit at the 99th percentile | 24 (24 to 24) | 24 (24 to 24) | 23 (23 to 24) | 0 (0 to 1) | 22 (20 to 23) | 24 (24 to 24) | 15.5 (11 to 20) | 71 (71 to 73) | 26 (18 to 35) |
| Two-largest, fit without the lost-outcome runs | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 96 (96 to 96) | 3 (1 to 7) |
| Plain, fit without the lost-outcome runs | 24 (24 to 24) | 24 (24 to 24) | 22 (21 to 23) | 8 (3 to 11) | 22 (19 to 23) | 24 (24 to 24) | 3 (2 to 5) | 78.5 (72 to 82) | 0 (0 to 2) |
| Two-largest, fit on fault-free runs only | 20 (16 to 22) | 20 (16 to 22) | 20 (16 to 22) | 10 (8 to 11) | 20 (16 to 22) | 20 (16 to 22) | 0 (0 to 0) | 69 (56 to 77) | 3 (2 to 5) |
| Plain, fit on fault-free runs only | 13 (5 to 20) | 4.5 (2 to 8) | 3 (0 to 4) | 0 (0 to 0) | 5.5 (3 to 9) | 7.5 (4 to 11) | 0 (0 to 0) | 22 (10 to 27) | 0 (0 to 0) |
| Two-largest of five, without canary and write probe | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 22.5 (19 to 24) | 24 (24 to 24) | 24 (24 to 24) | 0 (0 to 0) | 94.5 (91 to 96) | 0 (0 to 0) |
| Plain, five waiting times, without canary and write probe | 24 (24 to 24) | 24 (21 to 24) | 22 (19 to 23) | 0 (0 to 0) | 17 (14 to 23) | 24 (22 to 24) | 0 (0 to 0) | 69 (66 to 71) | 0 (0 to 1) |
| Largest only | 22.5 (21 to 23) | 21.5 (19 to 22) | 23 (19 to 23) | 23 (21 to 23) | 24 (22 to 24) | 23 (23 to 23) | 22 (20 to 23) | 89.5 (83 to 91) | 28 (19 to 45) |
| Three largest | 24 (24 to 24) | 24 (24 to 24) | 24 (24 to 24) | 12 (9 to 16) | 24 (24 to 24) | 24 (24 to 24) | 0 (0 to 1) | 84 (81 to 88) | 0 (0 to 0) |
| All seven, sorted in each row | 21 (18 to 23) | 4.5 (3 to 7) | 1 (0 to 2) | 0 (0 to 0) | 4 (2 to 5) | 22 (16 to 23) | 0 (0 to 0) | 27 (22 to 32) | 0 (0 to 0) |

## A raised value inserted into fault-free rows

The named waiting times of the fault-free rows that set the limit were replaced by one value, and the rows scored by the forests as fitted for the study. Share of these rows above the limit, mean over folds and configurations, two-largest form / plain form.

| Waiting times raised | Workload | 10 s | 20 s | 40 s | 60 s |
|---|---|---|---|---|---|
| Publication awaiting its outcome | L1 | 0.45 / 0.00 | 0.93 / 0.00 | 1.00 / 0.00 | 1.00 / 0.00 |
| Publication awaiting its outcome | L2 | 0.85 / 0.00 | 1.00 / 0.00 | 1.00 / 0.00 | 1.00 / 0.01 |
| Oldest open saga | L1 | 0.47 / 0.01 | 0.94 / 0.03 | 1.00 / 0.18 | 1.00 / 0.40 |
| Oldest open saga | L2 | 0.85 / 0.04 | 1.00 / 0.19 | 1.00 / 0.83 | 1.00 / 0.99 |
| Content's outbox | L1 | 0.47 / 0.02 | 0.94 / 0.04 | 1.00 / 0.11 | 1.00 / 0.13 |
| Content's outbox | L2 | 0.85 / 0.08 | 1.00 / 0.26 | 1.00 / 0.65 | 1.00 / 0.71 |
| Write probe | L1 | 0.11 / 0.00 | 0.90 / 0.01 | 1.00 / 0.03 | 1.00 / 0.04 |
| Write probe | L2 | 0.07 / 0.01 | 0.97 / 0.04 | 1.00 / 0.29 | 1.00 / 0.37 |
| Open saga and awaiting publication | L1 | 1.00 / 0.01 | 1.00 / 0.05 | 1.00 / 0.43 | 1.00 / 0.84 |
| Open saga and awaiting publication | L2 | 1.00 / 0.06 | 1.00 / 0.33 | 1.00 / 0.98 | 1.00 / 1.00 |
| Saga's outbox and awaiting publication | L1 | 1.00 / 0.09 | 1.00 / 0.37 | 1.00 / 0.86 | 1.00 / 0.93 |
| Saga's outbox and awaiting publication | L2 | 1.00 / 0.29 | 1.00 / 0.86 | 1.00 / 1.00 | 1.00 / 1.00 |
| Media's outbox, open saga and awaiting publication | L1 | 1.00 / 0.54 | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| Media's outbox, open saga and awaiting publication | L2 | 1.00 / 0.98 | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |

## Reading

- The plain form flags a row only when several waiting times are raised together. A single lost outcome raises one, the age of the oldest publication awaiting its outcome, and the plain form detected it in no run of any configuration.
- A looser limit does not change this, and neither does leaving out the canary and the write probe. Without these two signals the two-largest form raised no alarm in fault-free time and no longer detected the database lock.
- Fitted without the lost-outcome runs, the plain form detected some lost outcomes. The unlabelled fault runs in the fit therefore contribute to the difference.
- Both forms detected fewer faults when fitted on fault-free runs only. The forests of the study are fitted on the unlabelled rows of the training blocks, fault runs included, and their results rest on that rule, which was fixed in advance.
- These tests do not show that either form is to be preferred. The two-largest form detected more faults, the plain form raised fewer alarms in fault-free time, and the two-largest form does not show which waiting time rose.
