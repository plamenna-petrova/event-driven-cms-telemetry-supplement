# S5. Detection, false alarms and bursts with exact intervals

Computed from the machine-readable report of the scoring program (S6). Threshold detectors: runs detected of runs, the exact (Clopper-Pearson) 95% interval of the proportion, and the median delay with its range. Forest detectors: median over the 20 configurations [smallest-largest]. The intervals treat runs as independent, whereas runs of one block share limits and forests, so they are nominal.

## Detection: thresholds

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) | 12 of 12 [0.735, 1.000], 10.5 s (5.5-13.0) | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) |
| content-db-lock | L1 | 12 of 12 [0.735, 1.000], 30.7 s (23.8-52.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) |
| media-pod-replacement | L1 | 3 of 12 [0.055, 0.572], 10.7 s (10.6-15.4) | 0 of 12 [0.000, 0.265] | 3 of 12 [0.055, 0.572], 10.7 s (10.6-15.4) |
| content-media-packet-drop | L1 | 12 of 12 [0.735, 1.000], 25.9 s (18.9-36.3) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 25.9 s (18.9-36.3) |
| held-reply | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.9 s (14.0-22.0) | 12 of 12 [0.735, 1.000], 17.9 s (14.0-22.0) |
| single-lost-reply | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.7 s (13.7-20.7) | 12 of 12 [0.735, 1.000], 16.7 s (13.7-20.7) |
| held-outcome | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.4 s (13.7-19.8) | 12 of 12 [0.735, 1.000], 16.4 s (13.7-19.8) |
| single-lost-outcome | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.7 s (13.0-22.5) | 12 of 12 [0.735, 1.000], 16.7 s (13.0-22.5) |
| consumer-held-request | L1 | 12 of 12 [0.735, 1.000], 18.8 s (14.4-21.2) | 12 of 12 [0.735, 1.000], 18.7 s (14.6-20.1) | 12 of 12 [0.735, 1.000], 18.2 s (14.4-20.1) |
| malformed-message | L1 | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) | 12 of 12 [0.735, 1.000], 18.6 s (15.4-22.2) | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) |
| component-level | L1 | 39 of 48 [0.674, 0.911], 21.4 s (3.0-52.8) | 24 of 48 [0.352, 0.648], 11.3 s (5.5-20.8) | 39 of 48 [0.674, 0.911], 12.5 s (3.0-36.3) |
| item-level | L1 | 24 of 72 [0.227, 0.454], 14.3 s (6.8-21.2) | 72 of 72 [0.950, 1.000], 17.6 s (13.0-22.5) | 72 of 72 [0.950, 1.000], 16.5 s (6.8-22.5) |
| item-level without the malformed message | L1 | 12 of 60 [0.108, 0.323], 18.8 s (14.4-21.2) | 60 of 60 [0.940, 1.000], 17.4 s (13.0-22.5) | 60 of 60 [0.940, 1.000], 17.2 s (13.0-22.5) |
| four outbox item faults | L1 | 0 of 48 [0.000, 0.074] | 48 of 48 [0.926, 1.000], 16.8 s (13.0-22.5) | 48 of 48 [0.926, 1.000], 16.8 s (13.0-22.5) |
| broker-unavailable | L2 | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) | 12 of 12 [0.735, 1.000], 9.3 s (4.9-13.3) | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) |
| content-db-lock | L2 | 12 of 12 [0.735, 1.000], 28.3 s (22.8-35.6) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) |
| media-pod-replacement | L2 | 6 of 12 [0.211, 0.789], 12.6 s (8.7-15.2) | 0 of 12 [0.000, 0.265] | 6 of 12 [0.211, 0.789], 12.6 s (8.7-15.2) |
| content-media-packet-drop | L2 | 12 of 12 [0.735, 1.000], 26.1 s (18.8-34.2) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 26.1 s (18.8-34.2) |
| held-reply | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.5 s (14.9-20.4) | 12 of 12 [0.735, 1.000], 17.5 s (14.9-20.4) |
| single-lost-reply | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 18.2 s (13.4-21.1) | 12 of 12 [0.735, 1.000], 18.2 s (13.4-21.1) |
| held-outcome | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.0 s (14.6-20.5) | 12 of 12 [0.735, 1.000], 17.0 s (14.6-20.5) |
| single-lost-outcome | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 18.3 s (13.6-21.5) | 12 of 12 [0.735, 1.000], 18.3 s (13.6-21.5) |
| consumer-held-request | L2 | 12 of 12 [0.735, 1.000], 17.8 s (14.8-22.5) | 12 of 12 [0.735, 1.000], 17.3 s (14.4-22.2) | 12 of 12 [0.735, 1.000], 17.2 s (14.4-19.7) |
| malformed-message | L2 | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) | 12 of 12 [0.735, 1.000], 17.5 s (15.0-20.2) | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) |
| component-level | L2 | 42 of 48 [0.748, 0.953], 22.5 s (4.6-35.6) | 24 of 48 [0.352, 0.648], 10.7 s (4.9-19.8) | 42 of 48 [0.748, 0.953], 12.9 s (4.6-34.2) |
| item-level | L2 | 24 of 72 [0.227, 0.454], 12.5 s (5.7-22.5) | 72 of 72 [0.950, 1.000], 17.4 s (13.4-22.2) | 72 of 72 [0.950, 1.000], 17.0 s (5.7-21.5) |
| item-level without the malformed message | L2 | 12 of 60 [0.108, 0.323], 17.8 s (14.8-22.5) | 60 of 60 [0.940, 1.000], 17.4 s (13.4-22.2) | 60 of 60 [0.940, 1.000], 17.3 s (13.4-21.5) |
| four outbox item faults | L2 | 0 of 48 [0.000, 0.074] | 48 of 48 [0.926, 1.000], 17.5 s (13.4-21.5) | 48 of 48 [0.926, 1.000], 17.5 s (13.4-21.5) |
| broker-unavailable | both loads | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) | 24 of 24 [0.858, 1.000], 9.7 s (4.9-13.3) | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) |
| content-db-lock | both loads | 24 of 24 [0.858, 1.000], 30.2 s (22.8-52.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) |
| media-pod-replacement | both loads | 9 of 24 [0.188, 0.594], 12.1 s (8.7-15.4) | 0 of 24 [0.000, 0.142] | 9 of 24 [0.188, 0.594], 12.1 s (8.7-15.4) |
| content-media-packet-drop | both loads | 24 of 24 [0.858, 1.000], 26.1 s (18.8-36.3) | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 26.1 s (18.8-36.3) |
| held-reply | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.8 s (14.0-22.0) | 24 of 24 [0.858, 1.000], 17.8 s (14.0-22.0) |
| single-lost-reply | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.0 s (13.4-21.1) | 24 of 24 [0.858, 1.000], 17.0 s (13.4-21.1) |
| held-outcome | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 16.9 s (13.7-20.5) | 24 of 24 [0.858, 1.000], 16.9 s (13.7-20.5) |
| single-lost-outcome | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.3 s (13.0-22.5) | 24 of 24 [0.858, 1.000], 17.3 s (13.0-22.5) |
| consumer-held-request | both loads | 24 of 24 [0.858, 1.000], 18.7 s (14.4-22.5) | 24 of 24 [0.858, 1.000], 17.6 s (14.4-22.2) | 24 of 24 [0.858, 1.000], 17.4 s (14.4-20.1) |
| malformed-message | both loads | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) | 24 of 24 [0.858, 1.000], 18.1 s (15.0-22.2) | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) |
| component-level | both loads | 81 of 96 [0.755, 0.910], 22.2 s (3.0-52.8) | 48 of 96 [0.396, 0.604], 10.8 s (4.9-20.8) | 81 of 96 [0.755, 0.910], 12.8 s (3.0-36.3) |
| item-level | both loads | 48 of 144 [0.257, 0.417], 14.3 s (5.7-22.5) | 144 of 144 [0.975, 1.000], 17.5 s (13.0-22.5) | 144 of 144 [0.975, 1.000], 16.7 s (5.7-22.5) |
| item-level without the malformed message | both loads | 24 of 120 [0.133, 0.283], 18.7 s (14.4-22.5) | 120 of 120 [0.970, 1.000], 17.4 s (13.0-22.5) | 120 of 120 [0.970, 1.000], 17.3 s (13.0-22.5) |
| four outbox item faults | both loads | 0 of 96 [0.000, 0.038] | 96 of 96 [0.962, 1.000], 17.1 s (13.0-22.5) | 96 of 96 [0.962, 1.000], 17.1 s (13.0-22.5) |

### Extension against its parts: thresholds

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0 | 0 | 0 | 0 |
| content-db-lock | L1 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L1 | 0 | 0 | 3 | 0 |
| content-media-packet-drop | L1 | 0 | 0 | 12 | 0 |
| held-reply | L1 | 12 | 0 | 0 | 0 |
| single-lost-reply | L1 | 12 | 0 | 0 | 0 |
| held-outcome | L1 | 12 | 0 | 0 | 0 |
| single-lost-outcome | L1 | 12 | 0 | 0 | 0 |
| consumer-held-request | L1 | 0 | 0 | 0 | 0 |
| malformed-message | L1 | 0 | 0 | 0 | 0 |
| component-level | L1 | 0 | 0 | 15 | 0 |
| item-level | L1 | 48 | 0 | 0 | 0 |
| item-level without the malformed message | L1 | 48 | 0 | 0 | 0 |
| four outbox item faults | L1 | 48 | 0 | 0 | 0 |
| broker-unavailable | L2 | 0 | 0 | 0 | 0 |
| content-db-lock | L2 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L2 | 0 | 0 | 6 | 0 |
| content-media-packet-drop | L2 | 0 | 0 | 12 | 0 |
| held-reply | L2 | 12 | 0 | 0 | 0 |
| single-lost-reply | L2 | 12 | 0 | 0 | 0 |
| held-outcome | L2 | 12 | 0 | 0 | 0 |
| single-lost-outcome | L2 | 12 | 0 | 0 | 0 |
| consumer-held-request | L2 | 0 | 0 | 0 | 0 |
| malformed-message | L2 | 0 | 0 | 0 | 0 |
| component-level | L2 | 0 | 0 | 18 | 0 |
| item-level | L2 | 48 | 0 | 0 | 0 |
| item-level without the malformed message | L2 | 48 | 0 | 0 | 0 |
| four outbox item faults | L2 | 48 | 0 | 0 | 0 |
| broker-unavailable | both loads | 0 | 0 | 0 | 0 |
| content-db-lock | both loads | 0 | 0 | 0 | 0 |
| media-pod-replacement | both loads | 0 | 0 | 9 | 0 |
| content-media-packet-drop | both loads | 0 | 0 | 24 | 0 |
| held-reply | both loads | 24 | 0 | 0 | 0 |
| single-lost-reply | both loads | 24 | 0 | 0 | 0 |
| held-outcome | both loads | 24 | 0 | 0 | 0 |
| single-lost-outcome | both loads | 24 | 0 | 0 | 0 |
| consumer-held-request | both loads | 0 | 0 | 0 | 0 |
| malformed-message | both loads | 0 | 0 | 0 | 0 |
| component-level | both loads | 0 | 0 | 33 | 0 |
| item-level | both loads | 96 | 0 | 0 | 0 |
| item-level without the malformed message | both loads | 96 | 0 | 0 | 0 |
| four outbox item faults | both loads | 96 | 0 | 0 | 0 |

### Alarms outside the detection window: thresholds

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 | 0 |
| broker-unavailable | reliability alone | 0 | 0 |
| broker-unavailable | extension | 0 | 0 |
| content-db-lock | conventional | 0 | 0 |
| content-db-lock | reliability alone | 0 | 0 |
| content-db-lock | extension | 0 | 0 |
| media-pod-replacement | conventional | 0 | 0 |
| media-pod-replacement | reliability alone | 0 | 0 |
| media-pod-replacement | extension | 0 | 0 |
| content-media-packet-drop | conventional | 0 | 0 |
| content-media-packet-drop | reliability alone | 0 | 0 |
| content-media-packet-drop | extension | 0 | 0 |
| held-reply | conventional | 0 | 0 |
| held-reply | reliability alone | 0 | 0 |
| held-reply | extension | 0 | 0 |
| single-lost-reply | conventional | 0 | 24 |
| single-lost-reply | reliability alone | 0 | 0 |
| single-lost-reply | extension | 0 | 0 |
| held-outcome | conventional | 0 | 0 |
| held-outcome | reliability alone | 0 | 0 |
| held-outcome | extension | 0 | 0 |
| single-lost-outcome | conventional | 0 | 0 |
| single-lost-outcome | reliability alone | 0 | 0 |
| single-lost-outcome | extension | 0 | 0 |
| consumer-held-request | conventional | 0 | 0 |
| consumer-held-request | reliability alone | 0 | 0 |
| consumer-held-request | extension | 0 | 0 |
| malformed-message | conventional | 0 | 0 |
| malformed-message | reliability alone | 0 | 0 |
| malformed-message | extension | 0 | 0 |
| component-level | conventional | 0 | 0 |
| component-level | reliability alone | 0 | 0 |
| component-level | extension | 0 | 0 |
| item-level | conventional | 0 | 24 |
| item-level | reliability alone | 0 | 0 |
| item-level | extension | 0 | 0 |
| item-level without the malformed message | conventional | 0 | 24 |
| item-level without the malformed message | reliability alone | 0 | 0 |
| item-level without the malformed message | extension | 0 | 0 |
| four outbox item faults | conventional | 0 | 24 |
| four outbox item faults | reliability alone | 0 | 0 |
| four outbox item faults | extension | 0 | 0 |

## Detection: thresholds, node CPU limit variant

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) | 12 of 12 [0.735, 1.000], 10.5 s (5.5-13.0) | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) |
| content-db-lock | L1 | 12 of 12 [0.735, 1.000], 30.7 s (23.8-52.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) |
| media-pod-replacement | L1 | 10 of 12 [0.516, 0.979], 7.5 s (0.7-11.7) | 0 of 12 [0.000, 0.265] | 10 of 12 [0.516, 0.979], 7.5 s (0.7-11.7) |
| content-media-packet-drop | L1 | 12 of 12 [0.735, 1.000], 9.4 s (1.9-15.9) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 9.4 s (1.9-15.9) |
| held-reply | L1 | 11 of 12 [0.615, 0.998], 9.9 s (1.4-18.1) | 12 of 12 [0.735, 1.000], 17.9 s (14.0-22.0) | 12 of 12 [0.735, 1.000], 10.8 s (1.4-21.0) |
| single-lost-reply | L1 | 11 of 12 [0.615, 0.998], 8.7 s (1.5-15.7) | 12 of 12 [0.735, 1.000], 16.7 s (13.7-20.7) | 11 of 12 [0.615, 0.998], 8.7 s (1.5-15.7) |
| held-outcome | L1 | 9 of 12 [0.428, 0.945], 7.7 s (3.3-22.6) | 12 of 12 [0.735, 1.000], 16.4 s (13.7-19.8) | 10 of 12 [0.516, 0.979], 10.2 s (3.3-16.2) |
| single-lost-outcome | L1 | 11 of 12 [0.615, 0.998], 17.0 s (5.4-20.8) | 12 of 12 [0.735, 1.000], 16.7 s (13.0-22.5) | 12 of 12 [0.735, 1.000], 15.8 s (5.4-18.4) |
| consumer-held-request | L1 | 10 of 12 [0.516, 0.979], 13.1 s (6.2-17.7) | 12 of 12 [0.735, 1.000], 18.7 s (14.6-20.1) | 10 of 12 [0.516, 0.979], 13.1 s (6.2-17.7) |
| malformed-message | L1 | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) | 12 of 12 [0.735, 1.000], 18.6 s (15.4-22.2) | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) |
| component-level | L1 | 46 of 48 [0.857, 0.995], 9.0 s (0.7-52.8) | 24 of 48 [0.352, 0.648], 11.3 s (5.5-20.8) | 46 of 48 [0.857, 0.995], 9.0 s (0.7-20.8) |
| item-level | L1 | 64 of 72 [0.793, 0.951], 10.3 s (1.4-22.6) | 72 of 72 [0.950, 1.000], 17.6 s (13.0-22.5) | 67 of 72 [0.845, 0.977], 11.0 s (1.4-21.0) |
| item-level without the malformed message | L1 | 52 of 60 [0.754, 0.941], 10.2 s (1.4-22.6) | 60 of 60 [0.940, 1.000], 17.4 s (13.0-22.5) | 55 of 60 [0.816, 0.972], 11.6 s (1.4-21.0) |
| four outbox item faults | L1 | 42 of 48 [0.748, 0.953], 10.1 s (1.4-22.6) | 48 of 48 [0.926, 1.000], 16.8 s (13.0-22.5) | 45 of 48 [0.828, 0.987], 10.2 s (1.4-21.0) |
| broker-unavailable | L2 | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) | 12 of 12 [0.735, 1.000], 9.3 s (4.9-13.3) | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) |
| content-db-lock | L2 | 12 of 12 [0.735, 1.000], 28.3 s (22.8-35.6) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) |
| media-pod-replacement | L2 | 12 of 12 [0.735, 1.000], 10.0 s (8.0-14.2) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 10.0 s (8.0-14.2) |
| content-media-packet-drop | L2 | 12 of 12 [0.735, 1.000], 12.0 s (4.7-30.6) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 12.0 s (4.7-30.6) |
| held-reply | L2 | 7 of 12 [0.277, 0.848], 13.4 s (2.0-18.4) | 12 of 12 [0.735, 1.000], 17.5 s (14.9-20.4) | 12 of 12 [0.735, 1.000], 15.5 s (2.0-20.4) |
| single-lost-reply | L2 | 12 of 12 [0.735, 1.000], 12.5 s (0.9-19.4) | 12 of 12 [0.735, 1.000], 18.2 s (13.4-21.1) | 12 of 12 [0.735, 1.000], 12.5 s (0.9-19.4) |
| held-outcome | L2 | 4 of 12 [0.099, 0.651], 16.5 s (12.1-19.2) | 12 of 12 [0.735, 1.000], 17.0 s (14.6-20.5) | 12 of 12 [0.735, 1.000], 16.9 s (12.1-20.5) |
| single-lost-outcome | L2 | 11 of 12 [0.615, 0.998], 15.1 s (1.5-20.7) | 12 of 12 [0.735, 1.000], 18.3 s (13.6-21.5) | 12 of 12 [0.735, 1.000], 14.2 s (1.5-18.4) |
| consumer-held-request | L2 | 12 of 12 [0.735, 1.000], 16.9 s (7.3-19.7) | 12 of 12 [0.735, 1.000], 17.3 s (14.4-22.2) | 12 of 12 [0.735, 1.000], 16.1 s (7.3-19.7) |
| malformed-message | L2 | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) | 12 of 12 [0.735, 1.000], 17.5 s (15.0-20.2) | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) |
| component-level | L2 | 48 of 48 [0.926, 1.000], 10.5 s (4.6-35.6) | 24 of 48 [0.352, 0.648], 10.7 s (4.9-19.8) | 48 of 48 [0.926, 1.000], 10.4 s (4.6-30.6) |
| item-level | L2 | 58 of 72 [0.695, 0.889], 13.4 s (0.9-20.7) | 72 of 72 [0.950, 1.000], 17.4 s (13.4-22.2) | 72 of 72 [0.950, 1.000], 14.5 s (0.9-20.5) |
| item-level without the malformed message | L2 | 46 of 60 [0.640, 0.866], 15.4 s (0.9-20.7) | 60 of 60 [0.940, 1.000], 17.4 s (13.4-22.2) | 60 of 60 [0.940, 1.000], 15.4 s (0.9-20.5) |
| four outbox item faults | L2 | 34 of 48 [0.559, 0.830], 14.5 s (0.9-20.7) | 48 of 48 [0.926, 1.000], 17.5 s (13.4-21.5) | 48 of 48 [0.926, 1.000], 15.0 s (0.9-20.5) |
| broker-unavailable | both loads | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) | 24 of 24 [0.858, 1.000], 9.7 s (4.9-13.3) | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) |
| content-db-lock | both loads | 24 of 24 [0.858, 1.000], 30.2 s (22.8-52.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) |
| media-pod-replacement | both loads | 22 of 24 [0.730, 0.990], 9.7 s (0.7-14.2) | 0 of 24 [0.000, 0.142] | 22 of 24 [0.730, 0.990], 9.7 s (0.7-14.2) |
| content-media-packet-drop | both loads | 24 of 24 [0.858, 1.000], 10.0 s (1.9-30.6) | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 10.0 s (1.9-30.6) |
| held-reply | both loads | 18 of 24 [0.533, 0.902], 12.0 s (1.4-18.4) | 24 of 24 [0.858, 1.000], 17.8 s (14.0-22.0) | 24 of 24 [0.858, 1.000], 14.0 s (1.4-21.0) |
| single-lost-reply | both loads | 23 of 24 [0.789, 0.999], 10.1 s (0.9-19.4) | 24 of 24 [0.858, 1.000], 17.0 s (13.4-21.1) | 23 of 24 [0.789, 0.999], 10.1 s (0.9-19.4) |
| held-outcome | both loads | 13 of 24 [0.328, 0.744], 15.0 s (3.3-22.6) | 24 of 24 [0.858, 1.000], 16.9 s (13.7-20.5) | 22 of 24 [0.730, 0.990], 15.5 s (3.3-20.5) |
| single-lost-outcome | both loads | 22 of 24 [0.730, 0.990], 16.4 s (1.5-20.8) | 24 of 24 [0.858, 1.000], 17.3 s (13.0-22.5) | 24 of 24 [0.858, 1.000], 14.4 s (1.5-18.4) |
| consumer-held-request | both loads | 22 of 24 [0.730, 0.990], 14.9 s (6.2-19.7) | 24 of 24 [0.858, 1.000], 17.6 s (14.4-22.2) | 22 of 24 [0.730, 0.990], 14.6 s (6.2-19.7) |
| malformed-message | both loads | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) | 24 of 24 [0.858, 1.000], 18.1 s (15.0-22.2) | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) |
| component-level | both loads | 94 of 96 [0.927, 0.997], 10.0 s (0.7-52.8) | 48 of 96 [0.396, 0.604], 10.8 s (4.9-20.8) | 94 of 96 [0.927, 0.997], 9.9 s (0.7-30.6) |
| item-level | both loads | 122 of 144 [0.778, 0.902], 11.7 s (0.9-22.6) | 144 of 144 [0.975, 1.000], 17.5 s (13.0-22.5) | 139 of 144 [0.921, 0.989], 13.0 s (0.9-21.0) |
| item-level without the malformed message | both loads | 98 of 120 [0.736, 0.881], 13.4 s (0.9-22.6) | 120 of 120 [0.970, 1.000], 17.4 s (13.0-22.5) | 115 of 120 [0.905, 0.986], 14.3 s (0.9-21.0) |
| four outbox item faults | both loads | 76 of 96 [0.697, 0.868], 12.2 s (0.9-22.6) | 96 of 96 [0.962, 1.000], 17.1 s (13.0-22.5) | 93 of 96 [0.911, 0.994], 14.1 s (0.9-21.0) |

### Extension against its parts: thresholds, node CPU limit variant

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0 | 0 | 0 | 0 |
| content-db-lock | L1 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L1 | 0 | 0 | 10 | 0 |
| content-media-packet-drop | L1 | 0 | 0 | 12 | 0 |
| held-reply | L1 | 1 | 0 | 0 | 0 |
| single-lost-reply | L1 | 0 | 0 | 0 | 1 |
| held-outcome | L1 | 1 | 0 | 0 | 2 |
| single-lost-outcome | L1 | 1 | 0 | 0 | 0 |
| consumer-held-request | L1 | 0 | 0 | 0 | 2 |
| malformed-message | L1 | 0 | 0 | 0 | 0 |
| component-level | L1 | 0 | 0 | 22 | 0 |
| item-level | L1 | 3 | 0 | 0 | 5 |
| item-level without the malformed message | L1 | 3 | 0 | 0 | 5 |
| four outbox item faults | L1 | 3 | 0 | 0 | 3 |
| broker-unavailable | L2 | 0 | 0 | 0 | 0 |
| content-db-lock | L2 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L2 | 0 | 0 | 12 | 0 |
| content-media-packet-drop | L2 | 0 | 0 | 12 | 0 |
| held-reply | L2 | 5 | 0 | 0 | 0 |
| single-lost-reply | L2 | 0 | 0 | 0 | 0 |
| held-outcome | L2 | 8 | 0 | 0 | 0 |
| single-lost-outcome | L2 | 1 | 0 | 0 | 0 |
| consumer-held-request | L2 | 0 | 0 | 0 | 0 |
| malformed-message | L2 | 0 | 0 | 0 | 0 |
| component-level | L2 | 0 | 0 | 24 | 0 |
| item-level | L2 | 14 | 0 | 0 | 0 |
| item-level without the malformed message | L2 | 14 | 0 | 0 | 0 |
| four outbox item faults | L2 | 14 | 0 | 0 | 0 |
| broker-unavailable | both loads | 0 | 0 | 0 | 0 |
| content-db-lock | both loads | 0 | 0 | 0 | 0 |
| media-pod-replacement | both loads | 0 | 0 | 22 | 0 |
| content-media-packet-drop | both loads | 0 | 0 | 24 | 0 |
| held-reply | both loads | 6 | 0 | 0 | 0 |
| single-lost-reply | both loads | 0 | 0 | 0 | 1 |
| held-outcome | both loads | 9 | 0 | 0 | 2 |
| single-lost-outcome | both loads | 2 | 0 | 0 | 0 |
| consumer-held-request | both loads | 0 | 0 | 0 | 2 |
| malformed-message | both loads | 0 | 0 | 0 | 0 |
| component-level | both loads | 0 | 0 | 46 | 0 |
| item-level | both loads | 17 | 0 | 0 | 5 |
| item-level without the malformed message | both loads | 17 | 0 | 0 | 5 |
| four outbox item faults | both loads | 17 | 0 | 0 | 3 |

### Alarms outside the detection window: thresholds, node CPU limit variant

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 | 0 |
| broker-unavailable | reliability alone | 0 | 0 |
| broker-unavailable | extension | 0 | 0 |
| content-db-lock | conventional | 0 | 0 |
| content-db-lock | reliability alone | 0 | 0 |
| content-db-lock | extension | 0 | 0 |
| media-pod-replacement | conventional | 2 | 1 |
| media-pod-replacement | reliability alone | 0 | 0 |
| media-pod-replacement | extension | 2 | 1 |
| content-media-packet-drop | conventional | 0 | 0 |
| content-media-packet-drop | reliability alone | 0 | 0 |
| content-media-packet-drop | extension | 0 | 0 |
| held-reply | conventional | 0 | 0 |
| held-reply | reliability alone | 0 | 0 |
| held-reply | extension | 0 | 0 |
| single-lost-reply | conventional | 1 | 24 |
| single-lost-reply | reliability alone | 0 | 0 |
| single-lost-reply | extension | 1 | 0 |
| held-outcome | conventional | 2 | 0 |
| held-outcome | reliability alone | 0 | 0 |
| held-outcome | extension | 2 | 0 |
| single-lost-outcome | conventional | 0 | 1 |
| single-lost-outcome | reliability alone | 0 | 0 |
| single-lost-outcome | extension | 0 | 0 |
| consumer-held-request | conventional | 2 | 0 |
| consumer-held-request | reliability alone | 0 | 0 |
| consumer-held-request | extension | 2 | 0 |
| malformed-message | conventional | 0 | 0 |
| malformed-message | reliability alone | 0 | 0 |
| malformed-message | extension | 0 | 0 |
| component-level | conventional | 2 | 1 |
| component-level | reliability alone | 0 | 0 |
| component-level | extension | 2 | 1 |
| item-level | conventional | 5 | 25 |
| item-level | reliability alone | 0 | 0 |
| item-level | extension | 5 | 0 |
| item-level without the malformed message | conventional | 5 | 25 |
| item-level without the malformed message | reliability alone | 0 | 0 |
| item-level without the malformed message | extension | 5 | 0 |
| four outbox item faults | conventional | 3 | 25 |
| four outbox item faults | reliability alone | 0 | 0 |
| four outbox item faults | extension | 3 | 0 |

## Detection: thresholds, flow balance variant

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) | 12 of 12 [0.735, 1.000], 10.5 s (5.5-13.0) | 12 of 12 [0.735, 1.000], 5.7 s (3.0-9.0) |
| content-db-lock | L1 | 12 of 12 [0.735, 1.000], 30.7 s (23.8-52.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) | 12 of 12 [0.735, 1.000], 12.6 s (10.6-20.8) |
| media-pod-replacement | L1 | 3 of 12 [0.055, 0.572], 10.7 s (10.6-15.4) | 0 of 12 [0.000, 0.265] | 3 of 12 [0.055, 0.572], 10.7 s (10.6-15.4) |
| content-media-packet-drop | L1 | 12 of 12 [0.735, 1.000], 25.9 s (18.9-36.3) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 25.9 s (18.9-36.3) |
| held-reply | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.9 s (14.0-22.0) | 12 of 12 [0.735, 1.000], 17.9 s (14.0-22.0) |
| single-lost-reply | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.7 s (13.7-20.7) | 12 of 12 [0.735, 1.000], 16.7 s (13.7-20.7) |
| held-outcome | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.4 s (13.7-19.8) | 12 of 12 [0.735, 1.000], 16.4 s (13.7-19.8) |
| single-lost-outcome | L1 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 16.7 s (13.0-22.5) | 12 of 12 [0.735, 1.000], 16.7 s (13.0-22.5) |
| consumer-held-request | L1 | 12 of 12 [0.735, 1.000], 18.8 s (14.4-21.2) | 12 of 12 [0.735, 1.000], 18.7 s (14.6-20.1) | 12 of 12 [0.735, 1.000], 18.2 s (14.4-20.1) |
| malformed-message | L1 | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) | 12 of 12 [0.735, 1.000], 18.6 s (15.4-22.2) | 12 of 12 [0.735, 1.000], 10.7 s (6.8-14.2) |
| component-level | L1 | 39 of 48 [0.674, 0.911], 21.4 s (3.0-52.8) | 24 of 48 [0.352, 0.648], 11.3 s (5.5-20.8) | 39 of 48 [0.674, 0.911], 12.5 s (3.0-36.3) |
| item-level | L1 | 24 of 72 [0.227, 0.454], 14.3 s (6.8-21.2) | 72 of 72 [0.950, 1.000], 17.6 s (13.0-22.5) | 72 of 72 [0.950, 1.000], 16.5 s (6.8-22.5) |
| item-level without the malformed message | L1 | 12 of 60 [0.108, 0.323], 18.8 s (14.4-21.2) | 60 of 60 [0.940, 1.000], 17.4 s (13.0-22.5) | 60 of 60 [0.940, 1.000], 17.2 s (13.0-22.5) |
| four outbox item faults | L1 | 0 of 48 [0.000, 0.074] | 48 of 48 [0.926, 1.000], 16.8 s (13.0-22.5) | 48 of 48 [0.926, 1.000], 16.8 s (13.0-22.5) |
| broker-unavailable | L2 | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) | 12 of 12 [0.735, 1.000], 9.3 s (4.9-13.3) | 12 of 12 [0.735, 1.000], 6.7 s (4.6-10.6) |
| content-db-lock | L2 | 12 of 12 [0.735, 1.000], 28.3 s (22.8-35.6) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) | 12 of 12 [0.735, 1.000], 13.2 s (9.5-19.8) |
| media-pod-replacement | L2 | 7 of 12 [0.277, 0.848], 13.0 s (8.7-19.7) | 0 of 12 [0.000, 0.265] | 7 of 12 [0.277, 0.848], 13.0 s (8.7-19.7) |
| content-media-packet-drop | L2 | 12 of 12 [0.735, 1.000], 26.1 s (18.8-34.2) | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 26.1 s (18.8-34.2) |
| held-reply | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.5 s (14.9-20.4) | 12 of 12 [0.735, 1.000], 17.5 s (14.9-20.4) |
| single-lost-reply | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 18.2 s (13.4-21.1) | 12 of 12 [0.735, 1.000], 18.2 s (13.4-21.1) |
| held-outcome | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 17.0 s (14.6-20.5) | 12 of 12 [0.735, 1.000], 17.0 s (14.6-20.5) |
| single-lost-outcome | L2 | 0 of 12 [0.000, 0.265] | 12 of 12 [0.735, 1.000], 18.3 s (13.6-21.5) | 12 of 12 [0.735, 1.000], 18.3 s (13.6-21.5) |
| consumer-held-request | L2 | 12 of 12 [0.735, 1.000], 17.8 s (14.8-22.5) | 12 of 12 [0.735, 1.000], 17.3 s (14.4-22.2) | 12 of 12 [0.735, 1.000], 17.2 s (14.4-19.7) |
| malformed-message | L2 | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) | 12 of 12 [0.735, 1.000], 17.5 s (15.0-20.2) | 12 of 12 [0.735, 1.000], 8.5 s (5.7-10.2) |
| component-level | L2 | 43 of 48 [0.773, 0.965], 22.2 s (4.6-35.6) | 24 of 48 [0.352, 0.648], 10.7 s (4.9-19.8) | 43 of 48 [0.773, 0.965], 13.0 s (4.6-34.2) |
| item-level | L2 | 24 of 72 [0.227, 0.454], 12.5 s (5.7-22.5) | 72 of 72 [0.950, 1.000], 17.4 s (13.4-22.2) | 72 of 72 [0.950, 1.000], 17.0 s (5.7-21.5) |
| item-level without the malformed message | L2 | 12 of 60 [0.108, 0.323], 17.8 s (14.8-22.5) | 60 of 60 [0.940, 1.000], 17.4 s (13.4-22.2) | 60 of 60 [0.940, 1.000], 17.3 s (13.4-21.5) |
| four outbox item faults | L2 | 0 of 48 [0.000, 0.074] | 48 of 48 [0.926, 1.000], 17.5 s (13.4-21.5) | 48 of 48 [0.926, 1.000], 17.5 s (13.4-21.5) |
| broker-unavailable | both loads | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) | 24 of 24 [0.858, 1.000], 9.7 s (4.9-13.3) | 24 of 24 [0.858, 1.000], 6.1 s (3.0-10.6) |
| content-db-lock | both loads | 24 of 24 [0.858, 1.000], 30.2 s (22.8-52.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) | 24 of 24 [0.858, 1.000], 12.8 s (9.5-20.8) |
| media-pod-replacement | both loads | 10 of 24 [0.221, 0.634], 12.6 s (8.7-19.7) | 0 of 24 [0.000, 0.142] | 10 of 24 [0.221, 0.634], 12.6 s (8.7-19.7) |
| content-media-packet-drop | both loads | 24 of 24 [0.858, 1.000], 26.1 s (18.8-36.3) | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 26.1 s (18.8-36.3) |
| held-reply | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.8 s (14.0-22.0) | 24 of 24 [0.858, 1.000], 17.8 s (14.0-22.0) |
| single-lost-reply | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.0 s (13.4-21.1) | 24 of 24 [0.858, 1.000], 17.0 s (13.4-21.1) |
| held-outcome | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 16.9 s (13.7-20.5) | 24 of 24 [0.858, 1.000], 16.9 s (13.7-20.5) |
| single-lost-outcome | both loads | 0 of 24 [0.000, 0.142] | 24 of 24 [0.858, 1.000], 17.3 s (13.0-22.5) | 24 of 24 [0.858, 1.000], 17.3 s (13.0-22.5) |
| consumer-held-request | both loads | 24 of 24 [0.858, 1.000], 18.7 s (14.4-22.5) | 24 of 24 [0.858, 1.000], 17.6 s (14.4-22.2) | 24 of 24 [0.858, 1.000], 17.4 s (14.4-20.1) |
| malformed-message | both loads | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) | 24 of 24 [0.858, 1.000], 18.1 s (15.0-22.2) | 24 of 24 [0.858, 1.000], 9.2 s (5.7-14.2) |
| component-level | both loads | 82 of 96 [0.767, 0.918], 21.8 s (3.0-52.8) | 48 of 96 [0.396, 0.604], 10.8 s (4.9-20.8) | 82 of 96 [0.767, 0.918], 12.8 s (3.0-36.3) |
| item-level | both loads | 48 of 144 [0.257, 0.417], 14.3 s (5.7-22.5) | 144 of 144 [0.975, 1.000], 17.5 s (13.0-22.5) | 144 of 144 [0.975, 1.000], 16.7 s (5.7-22.5) |
| item-level without the malformed message | both loads | 24 of 120 [0.133, 0.283], 18.7 s (14.4-22.5) | 120 of 120 [0.970, 1.000], 17.4 s (13.0-22.5) | 120 of 120 [0.970, 1.000], 17.3 s (13.0-22.5) |
| four outbox item faults | both loads | 0 of 96 [0.000, 0.038] | 96 of 96 [0.962, 1.000], 17.1 s (13.0-22.5) | 96 of 96 [0.962, 1.000], 17.1 s (13.0-22.5) |

### Extension against its parts: thresholds, flow balance variant

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0 | 0 | 0 | 0 |
| content-db-lock | L1 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L1 | 0 | 0 | 3 | 0 |
| content-media-packet-drop | L1 | 0 | 0 | 12 | 0 |
| held-reply | L1 | 12 | 0 | 0 | 0 |
| single-lost-reply | L1 | 12 | 0 | 0 | 0 |
| held-outcome | L1 | 12 | 0 | 0 | 0 |
| single-lost-outcome | L1 | 12 | 0 | 0 | 0 |
| consumer-held-request | L1 | 0 | 0 | 0 | 0 |
| malformed-message | L1 | 0 | 0 | 0 | 0 |
| component-level | L1 | 0 | 0 | 15 | 0 |
| item-level | L1 | 48 | 0 | 0 | 0 |
| item-level without the malformed message | L1 | 48 | 0 | 0 | 0 |
| four outbox item faults | L1 | 48 | 0 | 0 | 0 |
| broker-unavailable | L2 | 0 | 0 | 0 | 0 |
| content-db-lock | L2 | 0 | 0 | 0 | 0 |
| media-pod-replacement | L2 | 0 | 0 | 7 | 0 |
| content-media-packet-drop | L2 | 0 | 0 | 12 | 0 |
| held-reply | L2 | 12 | 0 | 0 | 0 |
| single-lost-reply | L2 | 12 | 0 | 0 | 0 |
| held-outcome | L2 | 12 | 0 | 0 | 0 |
| single-lost-outcome | L2 | 12 | 0 | 0 | 0 |
| consumer-held-request | L2 | 0 | 0 | 0 | 0 |
| malformed-message | L2 | 0 | 0 | 0 | 0 |
| component-level | L2 | 0 | 0 | 19 | 0 |
| item-level | L2 | 48 | 0 | 0 | 0 |
| item-level without the malformed message | L2 | 48 | 0 | 0 | 0 |
| four outbox item faults | L2 | 48 | 0 | 0 | 0 |
| broker-unavailable | both loads | 0 | 0 | 0 | 0 |
| content-db-lock | both loads | 0 | 0 | 0 | 0 |
| media-pod-replacement | both loads | 0 | 0 | 10 | 0 |
| content-media-packet-drop | both loads | 0 | 0 | 24 | 0 |
| held-reply | both loads | 24 | 0 | 0 | 0 |
| single-lost-reply | both loads | 24 | 0 | 0 | 0 |
| held-outcome | both loads | 24 | 0 | 0 | 0 |
| single-lost-outcome | both loads | 24 | 0 | 0 | 0 |
| consumer-held-request | both loads | 0 | 0 | 0 | 0 |
| malformed-message | both loads | 0 | 0 | 0 | 0 |
| component-level | both loads | 0 | 0 | 34 | 0 |
| item-level | both loads | 96 | 0 | 0 | 0 |
| item-level without the malformed message | both loads | 96 | 0 | 0 | 0 |
| four outbox item faults | both loads | 96 | 0 | 0 | 0 |

### Alarms outside the detection window: thresholds, flow balance variant

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 | 0 |
| broker-unavailable | reliability alone | 0 | 0 |
| broker-unavailable | extension | 0 | 0 |
| content-db-lock | conventional | 0 | 0 |
| content-db-lock | reliability alone | 0 | 0 |
| content-db-lock | extension | 0 | 0 |
| media-pod-replacement | conventional | 0 | 0 |
| media-pod-replacement | reliability alone | 0 | 0 |
| media-pod-replacement | extension | 0 | 0 |
| content-media-packet-drop | conventional | 0 | 0 |
| content-media-packet-drop | reliability alone | 0 | 0 |
| content-media-packet-drop | extension | 0 | 0 |
| held-reply | conventional | 0 | 0 |
| held-reply | reliability alone | 0 | 0 |
| held-reply | extension | 0 | 0 |
| single-lost-reply | conventional | 0 | 24 |
| single-lost-reply | reliability alone | 0 | 0 |
| single-lost-reply | extension | 0 | 0 |
| held-outcome | conventional | 0 | 0 |
| held-outcome | reliability alone | 0 | 0 |
| held-outcome | extension | 0 | 0 |
| single-lost-outcome | conventional | 0 | 0 |
| single-lost-outcome | reliability alone | 0 | 0 |
| single-lost-outcome | extension | 0 | 0 |
| consumer-held-request | conventional | 0 | 0 |
| consumer-held-request | reliability alone | 0 | 0 |
| consumer-held-request | extension | 0 | 0 |
| malformed-message | conventional | 0 | 0 |
| malformed-message | reliability alone | 0 | 0 |
| malformed-message | extension | 0 | 0 |
| component-level | conventional | 0 | 0 |
| component-level | reliability alone | 0 | 0 |
| component-level | extension | 0 | 0 |
| item-level | conventional | 0 | 24 |
| item-level | reliability alone | 0 | 0 |
| item-level | extension | 0 | 0 |
| item-level without the malformed message | conventional | 0 | 24 |
| item-level without the malformed message | reliability alone | 0 | 0 |
| item-level without the malformed message | extension | 0 | 0 |
| four outbox item faults | conventional | 0 | 24 |
| four outbox item faults | reliability alone | 0 | 0 |
| four outbox item faults | extension | 0 | 0 |

## Detection: forest, two-largest

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 1 [0-1] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [10-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 12 [12-12] of 12 | 10 [10-10] of 12 |
| malformed-message | L1 | 8 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 25 [24-25] of 48 | 46 [45-47] of 48 |
| item-level | L1 | 53.5 [36-60] of 72 | 72 [72-72] of 72 | 69 [67-70] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 60 [60-60] of 60 | 57 [55-58] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 48 [48-48] of 48 | 47 [45-48] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 1 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| malformed-message | L2 | 5 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 30 [25-36] of 72 | 72 [72-72] of 72 | 72 [72-72] of 72 |
| item-level without the malformed message | L2 | 25 [20-30] of 60 | 60 [60-60] of 60 | 60 [60-60] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 48 [48-48] of 48 | 48 [48-48] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 1 [0-1] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [22-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| held-outcome | both loads | 9 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 24 [24-24] of 24 | 22 [22-22] of 24 |
| malformed-message | both loads | 14 [8-18] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 49 [48-49] of 96 | 94 [93-95] of 96 |
| item-level | both loads | 83 [66-96] of 144 | 144 [144-144] of 144 | 141 [139-142] of 144 |
| item-level without the malformed message | both loads | 68.5 [50-78] of 120 | 120 [120-120] of 120 | 117 [115-118] of 120 |
| four outbox item faults | both loads | 53 [35-61] of 96 | 96 [96-96] of 96 | 95 [93-96] of 96 |

### Extension against its parts: forest, two-largest

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 10 [10-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 1, 1 [0-1] | 10, 11 [10-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 2, 2.5 [1-9] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | L1 | 2, 4 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 1, 1 [0-1] | 20, 21 [20-23] | 0, 0 [0-0] |
| item-level | L1 | 12, 15.5 [8-32] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | L1 | 10, 11 [6-29] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | L1 | 10, 11 [6-28] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 5, 5 [3-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| malformed-message | L2 | 6, 7 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 40, 42 [36-47] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 34, 35 [30-40] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| four outbox item faults | L2 | 29, 30.5 [26-34] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 1, 1 [0-1] | 22, 23 [22-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4.5 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 7, 8 [4-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 6 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | both loads | 8, 10 [6-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 1, 1 [0-1] | 44, 45 [44-47] | 0, 0 [0-0] |
| item-level | both loads | 52, 57.5 [44-76] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | both loads | 44, 48 [38-68] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | both loads | 39, 41.5 [34-61] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, two-largest

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0.5 [0-1] |
| broker-unavailable | extension | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-1] |
| content-db-lock | extension | 0 [0-0] | 0.5 [0-2] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | extension | 1 [1-1] | 3 [1-4] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | reliability alone | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-2] | 0 [0-0] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 1 [0-2] |
| held-reply | extension | 0 [0-1] | 1 [0-2] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 0 [0-1] |
| single-lost-reply | extension | 0 [0-1] | 0 [0-1] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 0.5 [0-1] |
| single-lost-outcome | conventional | 0 [0-0] | 2 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| single-lost-outcome | extension | 0 [0-0] | 0 [0-0] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 1 [0-1] | 1.5 [1-3] |
| component-level | extension | 2 [1-3] | 3.5 [1-6] |
| item-level | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level | reliability alone | 0 [0-0] | 1 [0-3] |
| item-level | extension | 3 [2-5] | 2 [0-5] |
| item-level without the malformed message | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 1 [0-3] |
| item-level without the malformed message | extension | 3 [2-5] | 2 [0-5] |
| four outbox item faults | conventional | 1 [0-3] | 2.5 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 1 [0-3] |
| four outbox item faults | extension | 1 [0-3] | 1.5 [0-4] |

## Detection: forest, plain

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 0 [0-0] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [11-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 8 [4-12] of 12 | 12 [10-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 0 [0-0] of 12 | 9.5 [3-11] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 1 [1-3] of 12 | 10 [9-10] of 12 |
| malformed-message | L1 | 8 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 24 [24-24] of 48 | 46 [46-47] of 48 |
| item-level | L1 | 53.5 [36-60] of 72 | 45 [41-51] of 72 | 66 [58-67] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 33 [29-39] of 60 | 54 [46-55] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 32 [28-36] of 48 | 44 [37-45] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 1 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 0 [0-0] of 12 | 7 [5-9] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 11 [9-12] of 12 | 12 [11-12] of 12 |
| malformed-message | L2 | 5 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 30 [25-36] of 72 | 59 [57-60] of 72 | 67 [65-69] of 72 |
| item-level without the malformed message | L2 | 25 [20-30] of 60 | 47 [45-48] of 60 | 55 [53-57] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 36 [36-36] of 48 | 43 [41-45] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 0 [0-0] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [23-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 20 [16-24] of 24 | 24 [22-24] of 24 |
| held-outcome | both loads | 9 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 0 [0-0] of 24 | 16 [8-20] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 12 [10-14] of 24 | 22 [20-22] of 24 |
| malformed-message | both loads | 14 [8-18] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 48 [48-48] of 96 | 94 [94-95] of 96 |
| item-level | both loads | 83 [66-96] of 144 | 104 [98-110] of 144 | 132.5 [124-136] of 144 |
| item-level without the malformed message | both loads | 68.5 [50-78] of 120 | 80 [74-86] of 120 | 108.5 [100-112] of 120 |
| four outbox item faults | both loads | 53 [35-61] of 96 | 68 [64-72] of 96 | 87 [79-90] of 96 |

### Extension against its parts: forest, plain

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 3, 3 [0-8] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 9.5 [3-11] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 9, 9 [8-9] | 0, 0 [0-1] |
| malformed-message | L1 | 2, 4 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| item-level | L1 | 10, 13 [7-24] | 0, 0 [0-0] | 22, 20.5 [13-27] | 1, 1.5 [0-3] |
| item-level without the malformed message | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 22, 20.5 [13-27] | 1, 1.5 [0-3] |
| four outbox item faults | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 13, 12 [5-18] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [4-7] | 0, 0 [0-0] | 0, 0.5 [0-2] | 0, 0 [0-0] |
| malformed-message | L2 | 6, 7 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 35, 36.5 [30-42] | 0, 0 [0-0] | 7, 8 [6-10] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 29, 30 [27-35] | 0, 0 [0-0] | 7, 8 [6-10] | 0, 0 [0-0] |
| four outbox item faults | L2 | 24, 25 [23-29] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4 [2-7] | 0, 0 [0-0] | 3, 3 [0-8] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 17, 16 [8-20] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 5 [4-7] | 0, 0 [0-0] | 9, 9 [8-11] | 0, 0 [0-1] |
| malformed-message | both loads | 8, 10 [6-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 46, 46 [46-47] | 0, 0 [0-0] |
| item-level | both loads | 45, 50 [40-60] | 0, 0 [0-0] | 29, 29 [21-35] | 1, 1.5 [0-3] |
| item-level without the malformed message | both loads | 37, 40 [34-50] | 0, 0 [0-0] | 29, 29 [21-35] | 1, 1.5 [0-3] |
| four outbox item faults | both loads | 32, 34 [29-44] | 0, 0 [0-0] | 20, 19.5 [12-24] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, plain

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0 [0-0] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-0] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-0] |
| content-db-lock | extension | 0 [0-0] | 0.5 [0-1] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 0 [0-0] |
| media-pod-replacement | extension | 1 [1-1] | 2 [0-2] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | reliability alone | 0 [0-0] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-1] | 0 [0-0] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 0 [0-0] |
| held-reply | extension | 0 [0-1] | 0 [0-1] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 4 [0-8] |
| single-lost-reply | extension | 0 [0-1] | 4 [0-8] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 0.5 [0-1] |
| single-lost-outcome | conventional | 0 [0-0] | 2 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 16.5 [10-23] |
| single-lost-outcome | extension | 0 [0-0] | 18 [11-25] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-1] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-2] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 0 [0-0] | 0 [0-0] |
| component-level | extension | 2 [1-2] | 2 [0-3] |
| item-level | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level | reliability alone | 0 [0-0] | 20 [15-25] |
| item-level | extension | 3 [2-5] | 23 [15-30] |
| item-level without the malformed message | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 20 [15-25] |
| item-level without the malformed message | extension | 3 [2-5] | 23 [15-30] |
| four outbox item faults | conventional | 1 [0-3] | 2.5 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 20 [15-25] |
| four outbox item faults | extension | 1 [0-3] | 22 [15-29] |

## Detection: forest, two-largest, not scored

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 1 [0-1] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [10-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 12 [12-12] of 12 | 10 [10-10] of 12 |
| malformed-message | L1 | 9.5 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 25 [24-25] of 48 | 46 [45-47] of 48 |
| item-level | L1 | 55 [36-59] of 72 | 72 [72-72] of 72 | 69 [67-70] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 60 [60-60] of 60 | 57 [55-58] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 48 [48-48] of 48 | 47 [45-48] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 1 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| malformed-message | L2 | 6 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 30 [23-36] of 72 | 72 [72-72] of 72 | 72 [72-72] of 72 |
| item-level without the malformed message | L2 | 24 [20-30] of 60 | 60 [60-60] of 60 | 60 [60-60] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 48 [48-48] of 48 | 48 [48-48] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 1 [0-1] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [22-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| held-outcome | both loads | 8.5 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 24 [24-24] of 24 | 22 [22-22] of 24 |
| malformed-message | both loads | 15 [11-21] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 49 [48-49] of 96 | 94 [93-95] of 96 |
| item-level | both loads | 85 [64-94] of 144 | 144 [144-144] of 144 | 141 [139-142] of 144 |
| item-level without the malformed message | both loads | 68.5 [51-78] of 120 | 120 [120-120] of 120 | 117 [115-118] of 120 |
| four outbox item faults | both loads | 52.5 [36-61] of 96 | 96 [96-96] of 96 | 95 [93-96] of 96 |

### Extension against its parts: forest, two-largest, not scored

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 10 [10-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 0, 0.5 [0-1] | 10, 11 [10-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 2, 2.5 [1-9] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | L1 | 0, 2.5 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 0, 0.5 [0-1] | 20, 21 [20-22] | 0, 0 [0-0] |
| item-level | L1 | 10, 13.5 [8-33] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | L1 | 10, 11 [6-29] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | L1 | 10, 11 [6-28] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 5, 5 [3-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| malformed-message | L2 | 5, 6 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 39, 42 [36-49] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 34, 36 [30-40] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| four outbox item faults | L2 | 29, 30.5 [26-34] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 0, 0.5 [0-1] | 22, 23 [22-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4.5 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14.5 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 7, 8 [4-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 6 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | both loads | 5, 9 [3-13] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 0, 0.5 [0-1] | 44, 45 [44-46] | 0, 0 [0-0] |
| item-level | both loads | 49, 56.5 [46-78] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | both loads | 44, 48 [38-67] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | both loads | 39, 42 [34-60] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, two-largest, not scored

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0 [0-1] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-1] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-1] |
| content-db-lock | extension | 0 [0-0] | 1 [0-1] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | extension | 1 [1-1] | 3 [1-4] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-1] |
| content-media-packet-drop | reliability alone | 0.5 [0-1] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-2] | 0 [0-1] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 1 [0-1] |
| held-reply | extension | 0 [0-1] | 1 [0-2] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 0 [0-1] |
| single-lost-reply | extension | 0 [0-1] | 0 [0-1] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 0.5 [0-1] |
| single-lost-outcome | conventional | 0 [0-0] | 2 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| single-lost-outcome | extension | 0 [0-0] | 0 [0-0] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 0.5 [0-1] | 1.5 [0-3] |
| component-level | extension | 2 [1-3] | 4 [1-6] |
| item-level | conventional | 3 [2-5] | 4 [0-6] |
| item-level | reliability alone | 0 [0-0] | 1 [0-2] |
| item-level | extension | 3 [2-5] | 2 [0-5] |
| item-level without the malformed message | conventional | 3 [2-5] | 4 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 1 [0-2] |
| item-level without the malformed message | extension | 3 [2-5] | 2 [0-5] |
| four outbox item faults | conventional | 1 [0-3] | 3 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 1 [0-2] |
| four outbox item faults | extension | 1 [0-3] | 1.5 [0-4] |

## Detection: forest, plain, not scored

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 0 [0-0] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [11-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 8 [6-12] of 12 | 12 [11-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 0 [0-0] of 12 | 9.5 [3-11] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 1 [1-4] of 12 | 10 [9-10] of 12 |
| malformed-message | L1 | 9.5 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 24 [24-24] of 48 | 46 [46-47] of 48 |
| item-level | L1 | 55 [36-59] of 72 | 45 [43-52] of 72 | 66 [58-67] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 33 [31-40] of 60 | 54 [46-55] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 32 [30-36] of 48 | 44 [37-45] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 1 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 0 [0-0] of 12 | 7 [5-9] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 12 [8-12] of 12 | 12 [10-12] of 12 |
| malformed-message | L2 | 6 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 30 [23-36] of 72 | 60 [56-60] of 72 | 67 [64-69] of 72 |
| item-level without the malformed message | L2 | 24 [20-30] of 60 | 48 [44-48] of 60 | 55 [52-57] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 36 [36-36] of 48 | 43 [41-45] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 0 [0-0] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [23-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 20 [18-24] of 24 | 24 [23-24] of 24 |
| held-outcome | both loads | 8.5 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 0 [0-0] of 24 | 16 [8-20] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 13 [9-15] of 24 | 22 [19-22] of 24 |
| malformed-message | both loads | 15 [11-21] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 48 [48-48] of 96 | 94 [94-95] of 96 |
| item-level | both loads | 85 [64-94] of 144 | 104.5 [99-111] of 144 | 132.5 [125-136] of 144 |
| item-level without the malformed message | both loads | 68.5 [51-78] of 120 | 80.5 [75-87] of 120 | 108.5 [101-112] of 120 |
| four outbox item faults | both loads | 52.5 [36-61] of 96 | 68 [66-72] of 96 | 87 [80-90] of 96 |

### Extension against its parts: forest, plain, not scored

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 2, 3.5 [0-6] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 9.5 [3-11] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 9, 9 [6-9] | 0, 0 [0-1] |
| malformed-message | L1 | 0, 2.5 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| item-level | L1 | 8, 11 [6-23] | 0, 0 [0-0] | 21, 21 [13-25] | 1, 1 [1-3] |
| item-level without the malformed message | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 21, 21 [13-25] | 1, 1 [1-3] |
| four outbox item faults | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 12, 12 [5-16] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [3-7] | 0, 0 [0-0] | 0, 0 [0-3] | 0, 0 [0-0] |
| malformed-message | L2 | 5, 6 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 34, 36 [32-44] | 0, 0 [0-0] | 7, 8 [5-10] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 29, 30.5 [27-35] | 0, 0 [0-0] | 7, 8 [5-10] | 0, 0 [0-0] |
| four outbox item faults | L2 | 24, 25 [23-29] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4 [2-7] | 0, 0 [0-0] | 2, 3.5 [0-6] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14.5 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 17, 16 [8-20] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 5 [3-7] | 0, 0 [0-0] | 9, 9 [7-12] | 0, 0 [0-1] |
| malformed-message | both loads | 5, 9 [3-13] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 46, 46 [46-47] | 0, 0 [0-0] |
| item-level | both loads | 42, 48.5 [42-61] | 0, 0 [0-0] | 28, 29 [18-34] | 1, 1 [1-3] |
| item-level without the malformed message | both loads | 37, 40 [34-50] | 0, 0 [0-0] | 28, 29 [18-34] | 1, 1 [1-3] |
| four outbox item faults | both loads | 32, 34 [29-44] | 0, 0 [0-0] | 19, 19.5 [11-24] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, plain, not scored

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0 [0-0] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-0] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-0] |
| content-db-lock | extension | 0 [0-0] | 0.5 [0-1] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 0 [0-0] |
| media-pod-replacement | extension | 1 [1-1] | 2 [0-2] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-1] |
| content-media-packet-drop | reliability alone | 0 [0-0] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-1] | 0 [0-1] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 0 [0-0] |
| held-reply | extension | 0 [0-1] | 0 [0-1] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 4 [0-6] |
| single-lost-reply | extension | 0 [0-1] | 4 [0-6] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 0.5 [0-2] |
| single-lost-outcome | conventional | 0 [0-0] | 2 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 18 [11-22] |
| single-lost-outcome | extension | 0 [0-0] | 19.5 [12-23] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 0 [0-0] | 0 [0-0] |
| component-level | extension | 2 [1-2] | 2 [0-3] |
| item-level | conventional | 3 [2-5] | 4 [0-6] |
| item-level | reliability alone | 0 [0-0] | 21.5 [15-25] |
| item-level | extension | 3 [2-5] | 23.5 [16-30] |
| item-level without the malformed message | conventional | 3 [2-5] | 4 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 21.5 [15-25] |
| item-level without the malformed message | extension | 3 [2-5] | 23.5 [16-30] |
| four outbox item faults | conventional | 1 [0-3] | 3 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 21.5 [15-25] |
| four outbox item faults | extension | 1 [0-3] | 23 [16-29] |

## Detection: single forest, two-largest

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 1 [0-3] of 12 | 12 [12-12] of 12 | 9 [5-11] of 12 |
| content-db-lock | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-4] of 12 |
| media-pod-replacement | L1 | 0 [0-0] of 12 | 1 [0-1] of 12 | 0 [0-0] of 12 |
| content-media-packet-drop | L1 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| held-reply | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| single-lost-reply | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| held-outcome | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| single-lost-outcome | L1 | 0.5 [0-1] of 12 | 12 [12-12] of 12 | 0.5 [0-1] of 12 |
| consumer-held-request | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| malformed-message | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| component-level | L1 | 1 [0-3] of 48 | 25 [24-25] of 48 | 9.5 [5-15] of 48 |
| item-level | L1 | 0.5 [0-1] of 72 | 72 [72-72] of 72 | 0.5 [0-1] of 72 |
| item-level without the malformed message | L1 | 0.5 [0-1] of 60 | 60 [60-60] of 60 | 0.5 [0-1] of 60 |
| four outbox item faults | L1 | 0.5 [0-1] of 48 | 48 [48-48] of 48 | 0.5 [0-1] of 48 |
| broker-unavailable | L2 | 10 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 7 [2-11] of 12 | 12 [12-12] of 12 | 11.5 [8-12] of 12 |
| media-pod-replacement | L2 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| content-media-packet-drop | L2 | 4 [2-8] of 12 | 0 [0-0] of 12 | 5 [1-10] of 12 |
| held-reply | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-1] of 12 |
| single-lost-reply | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| held-outcome | L2 | 0 [0-1] of 12 | 12 [12-12] of 12 | 1 [0-1] of 12 |
| single-lost-outcome | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| consumer-held-request | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| malformed-message | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| component-level | L2 | 20 [9-30] of 48 | 24 [24-24] of 48 | 27.5 [21-34] of 48 |
| item-level | L2 | 0 [0-1] of 72 | 72 [72-72] of 72 | 1 [0-2] of 72 |
| item-level without the malformed message | L2 | 0 [0-1] of 60 | 60 [60-60] of 60 | 1 [0-2] of 60 |
| four outbox item faults | L2 | 0 [0-1] of 48 | 48 [48-48] of 48 | 1 [0-2] of 48 |
| broker-unavailable | both loads | 11 [6-15] of 24 | 24 [24-24] of 24 | 21 [17-23] of 24 |
| content-db-lock | both loads | 7 [2-11] of 24 | 24 [24-24] of 24 | 12 [8-16] of 24 |
| media-pod-replacement | both loads | 0 [0-0] of 24 | 1 [0-1] of 24 | 0 [0-0] of 24 |
| content-media-packet-drop | both loads | 4 [2-8] of 24 | 0 [0-0] of 24 | 5 [1-10] of 24 |
| held-reply | both loads | 0 [0-0] of 24 | 24 [24-24] of 24 | 0 [0-1] of 24 |
| single-lost-reply | both loads | 0 [0-0] of 24 | 24 [24-24] of 24 | 0 [0-0] of 24 |
| held-outcome | both loads | 0 [0-1] of 24 | 24 [24-24] of 24 | 1 [0-1] of 24 |
| single-lost-outcome | both loads | 0.5 [0-1] of 24 | 24 [24-24] of 24 | 0.5 [0-1] of 24 |
| consumer-held-request | both loads | 0 [0-0] of 24 | 24 [24-24] of 24 | 0 [0-0] of 24 |
| malformed-message | both loads | 0 [0-0] of 24 | 24 [24-24] of 24 | 0 [0-0] of 24 |
| component-level | both loads | 21.5 [10-32] of 96 | 49 [48-49] of 96 | 37.5 [26-48] of 96 |
| item-level | both loads | 1 [0-1] of 144 | 144 [144-144] of 144 | 1.5 [1-2] of 144 |
| item-level without the malformed message | both loads | 1 [0-1] of 120 | 120 [120-120] of 120 | 1.5 [1-2] of 120 |
| four outbox item faults | both loads | 1 [0-1] of 96 | 96 [96-96] of 96 | 1.5 [1-2] of 96 |

### Extension against its parts: single forest, two-largest

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 9, 7.5 [4-11] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 3 [1-7] |
| content-db-lock | L1 | 0, 0 [0-4] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [8-12] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-1] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-reply | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| single-lost-reply | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| held-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| single-lost-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11.5 [11-12] |
| consumer-held-request | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| malformed-message | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| component-level | L1 | 9, 8 [4-14] | 0, 0 [0-0] | 0, 0 [0-0] | 15, 15 [10-19] |
| item-level | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 71, 71.5 [71-72] |
| item-level without the malformed message | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 59, 59.5 [59-60] |
| four outbox item faults | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 47, 47.5 [47-48] |
| broker-unavailable | L2 | 0, 2 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 5, 4 [0-6] | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0.5 [0-4] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 1 [0-5] | 0, 1 [0-3] | 3, 5 [1-10] | 0, 0 [0-0] |
| held-reply | L2 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [11-12] |
| single-lost-reply | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| held-outcome | L2 | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-12] |
| single-lost-outcome | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| consumer-held-request | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| malformed-message | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| component-level | L2 | 5, 7.5 [2-14] | 0, 1 [0-4] | 3, 5 [1-10] | 0, 0.5 [0-4] |
| item-level | L2 | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 71, 71 [70-72] |
| item-level without the malformed message | L2 | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 59, 59 [58-60] |
| four outbox item faults | L2 | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 47, 47 [46-48] |
| broker-unavailable | both loads | 9, 10 [7-14] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 3 [1-7] |
| content-db-lock | both loads | 5, 5 [2-8] | 0, 0 [0-1] | 0, 0 [0-0] | 12, 12 [8-16] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-1] |
| content-media-packet-drop | both loads | 0, 1 [0-5] | 0, 1 [0-3] | 3, 5 [1-10] | 0, 0 [0-0] |
| held-reply | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [23-24] |
| single-lost-reply | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] |
| held-outcome | both loads | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-24] |
| single-lost-outcome | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23.5 [23-24] |
| consumer-held-request | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] |
| malformed-message | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] |
| component-level | both loads | 14, 15 [10-26] | 0, 1 [0-4] | 3, 5 [1-10] | 15, 15.5 [10-23] |
| item-level | both loads | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 142, 142.5 [142-143] |
| item-level without the malformed message | both loads | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 118, 118.5 [118-119] |
| four outbox item faults | both loads | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 94, 94.5 [94-95] |

### Alarms outside the detection window: single forest, two-largest

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 2 [0-4] |
| broker-unavailable | reliability alone | 0 [0-0] | 1 [0-1] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-3] |
| content-db-lock | conventional | 0 [0-0] | 1 [0-2] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-1] |
| content-db-lock | extension | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | conventional | 0 [0-0] | 0 [0-1] |
| media-pod-replacement | reliability alone | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | extension | 0 [0-0] | 0 [0-1] |
| content-media-packet-drop | conventional | 0 [0-1] | 0 [0-1] |
| content-media-packet-drop | reliability alone | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | extension | 0 [0-1] | 0 [0-1] |
| held-reply | conventional | 0 [0-0] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 1 [0-2] |
| held-reply | extension | 0 [0-0] | 0 [0-1] |
| single-lost-reply | conventional | 0 [0-0] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 0 [0-1] |
| single-lost-reply | extension | 0 [0-0] | 0 [0-1] |
| held-outcome | conventional | 0 [0-0] | 0 [0-1] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 0 [0-0] | 0 [0-1] |
| single-lost-outcome | conventional | 0 [0-0] | 0 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| single-lost-outcome | extension | 0 [0-0] | 3 [0-4] |
| consumer-held-request | conventional | 0 [0-0] | 0.5 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 0 [0-0] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 0 [0-1] | 3 [1-6] |
| component-level | reliability alone | 1 [0-1] | 2 [1-3] |
| component-level | extension | 0 [0-1] | 1.5 [0-5] |
| item-level | conventional | 0 [0-0] | 0.5 [0-5] |
| item-level | reliability alone | 0 [0-0] | 1 [0-2] |
| item-level | extension | 0 [0-0] | 4 [0-7] |
| item-level without the malformed message | conventional | 0 [0-0] | 0.5 [0-5] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 1 [0-2] |
| item-level without the malformed message | extension | 0 [0-0] | 4 [0-7] |
| four outbox item faults | conventional | 0 [0-0] | 0 [0-4] |
| four outbox item faults | reliability alone | 0 [0-0] | 1 [0-2] |
| four outbox item faults | extension | 0 [0-0] | 3 [0-6] |

## Detection: single forest, plain

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 1 [0-3] of 12 | 12 [12-12] of 12 | 12 [9-12] of 12 |
| content-db-lock | L1 | 0 [0-0] of 12 | 12 [11-12] of 12 | 1 [0-4] of 12 |
| media-pod-replacement | L1 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| content-media-packet-drop | L1 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-2] of 12 |
| held-reply | L1 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-0] of 12 |
| single-lost-reply | L1 | 0 [0-0] of 12 | 7 [4-12] of 12 | 0 [0-0] of 12 |
| held-outcome | L1 | 0 [0-0] of 12 | 11 [11-11] of 12 | 0 [0-1] of 12 |
| single-lost-outcome | L1 | 0.5 [0-1] of 12 | 0 [0-0] of 12 | 0 [0-1] of 12 |
| consumer-held-request | L1 | 0 [0-0] of 12 | 1 [1-2] of 12 | 0 [0-0] of 12 |
| malformed-message | L1 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| component-level | L1 | 1 [0-3] of 48 | 24 [23-24] of 48 | 12 [9-16] of 48 |
| item-level | L1 | 0.5 [0-1] of 72 | 31 [28-37] of 72 | 1 [0-2] of 72 |
| item-level without the malformed message | L1 | 0.5 [0-1] of 60 | 31 [28-37] of 60 | 1 [0-2] of 60 |
| four outbox item faults | L1 | 0.5 [0-1] of 48 | 30 [27-35] of 48 | 1 [0-2] of 48 |
| broker-unavailable | L2 | 10 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 7 [2-11] of 12 | 12 [12-12] of 12 | 12 [8-12] of 12 |
| media-pod-replacement | L2 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| content-media-packet-drop | L2 | 4 [2-8] of 12 | 0 [0-0] of 12 | 3 [0-6] of 12 |
| held-reply | L2 | 0 [0-0] of 12 | 12 [12-12] of 12 | 0 [0-1] of 12 |
| single-lost-reply | L2 | 0 [0-0] of 12 | 12 [10-12] of 12 | 0 [0-0] of 12 |
| held-outcome | L2 | 0 [0-1] of 12 | 12 [12-12] of 12 | 1 [1-1] of 12 |
| single-lost-outcome | L2 | 0 [0-0] of 12 | 0 [0-0] of 12 | 0 [0-0] of 12 |
| consumer-held-request | L2 | 0 [0-0] of 12 | 10 [6-12] of 12 | 0 [0-0] of 12 |
| malformed-message | L2 | 0 [0-0] of 12 | 1 [0-3] of 12 | 0 [0-0] of 12 |
| component-level | L2 | 20 [9-30] of 48 | 24 [24-24] of 48 | 27 [20-30] of 48 |
| item-level | L2 | 0 [0-1] of 72 | 46.5 [41-51] of 72 | 1 [1-2] of 72 |
| item-level without the malformed message | L2 | 0 [0-1] of 60 | 46 [41-48] of 60 | 1 [1-2] of 60 |
| four outbox item faults | L2 | 0 [0-1] of 48 | 36 [34-36] of 48 | 1 [1-2] of 48 |
| broker-unavailable | both loads | 11 [6-15] of 24 | 24 [24-24] of 24 | 24 [21-24] of 24 |
| content-db-lock | both loads | 7 [2-11] of 24 | 24 [23-24] of 24 | 12 [8-16] of 24 |
| media-pod-replacement | both loads | 0 [0-0] of 24 | 0 [0-0] of 24 | 0 [0-0] of 24 |
| content-media-packet-drop | both loads | 4 [2-8] of 24 | 0 [0-0] of 24 | 3 [0-7] of 24 |
| held-reply | both loads | 0 [0-0] of 24 | 24 [24-24] of 24 | 0 [0-1] of 24 |
| single-lost-reply | both loads | 0 [0-0] of 24 | 18 [16-24] of 24 | 0 [0-0] of 24 |
| held-outcome | both loads | 0 [0-1] of 24 | 23 [23-23] of 24 | 1 [1-2] of 24 |
| single-lost-outcome | both loads | 0.5 [0-1] of 24 | 0 [0-0] of 24 | 0 [0-1] of 24 |
| consumer-held-request | both loads | 0 [0-0] of 24 | 11 [7-14] of 24 | 0 [0-0] of 24 |
| malformed-message | both loads | 0 [0-0] of 24 | 1 [0-3] of 24 | 0 [0-0] of 24 |
| component-level | both loads | 21.5 [10-32] of 96 | 48 [47-48] of 96 | 40 [29-45] of 96 |
| item-level | both loads | 1 [0-1] of 144 | 77 [71-84] of 144 | 2 [1-3] of 144 |
| item-level without the malformed message | both loads | 1 [0-1] of 120 | 77 [70-84] of 120 | 2 [1-3] of 120 |
| four outbox item faults | both loads | 1 [0-1] of 96 | 65 [63-71] of 96 | 2 [1-3] of 96 |

### Extension against its parts: single forest, plain

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 11, 10 [8-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-3] |
| content-db-lock | L1 | 0, 1 [0-4] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 11 [8-12] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-2] | 0, 0 [0-0] | 0, 0 [0-2] | 0, 0 [0-0] |
| held-reply | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] |
| single-lost-reply | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 5, 7 [4-12] |
| held-outcome | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [10-11] |
| single-lost-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-1] | 0, 0 [0-1] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [1-2] |
| malformed-message | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 11, 11 [8-15] | 0, 0 [0-0] | 0, 0 [0-2] | 12, 12 [8-15] |
| item-level | L1 | 0, 0 [0-1] | 0, 0 [0-1] | 0, 0 [0-1] | 29, 30.5 [28-36] |
| item-level without the malformed message | L1 | 0, 0 [0-1] | 0, 0 [0-1] | 0, 0 [0-1] | 29, 30.5 [28-36] |
| four outbox item faults | L1 | 0, 0 [0-1] | 0, 0 [0-1] | 0, 0 [0-1] | 28, 29.5 [27-34] |
| broker-unavailable | L2 | 0, 2 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 5, 4.5 [0-9] | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-4] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 1 [0-3] | 0, 2.5 [0-7] | 3, 3 [0-6] | 0, 0 [0-0] |
| held-reply | L2 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [11-12] |
| single-lost-reply | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [10-12] |
| held-outcome | L2 | 1, 1 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-11] |
| single-lost-outcome | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 10, 10 [6-12] |
| malformed-message | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 1 [0-3] |
| component-level | L2 | 5, 8 [1-16] | 0, 2.5 [0-7] | 3, 3 [0-6] | 0, 0 [0-4] |
| item-level | L2 | 1, 1 [0-2] | 0, 0 [0-0] | 0, 0 [0-0] | 45, 45.5 [39-50] |
| item-level without the malformed message | L2 | 1, 1 [0-2] | 0, 0 [0-0] | 0, 0 [0-0] | 45, 45 [39-47] |
| four outbox item faults | L2 | 1, 1 [0-2] | 0, 0 [0-0] | 0, 0 [0-0] | 35, 34.5 [32-35] |
| broker-unavailable | both loads | 11, 12.5 [8-17] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-3] |
| content-db-lock | both loads | 5, 5 [1-11] | 0, 0 [0-1] | 0, 0 [0-0] | 12, 12 [8-16] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 1 [0-3] | 0, 2.5 [0-7] | 3, 3 [0-7] | 0, 0 [0-0] |
| held-reply | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [23-24] |
| single-lost-reply | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 17, 18 [16-24] |
| held-outcome | both loads | 1, 1 [0-2] | 0, 0 [0-0] | 0, 0 [0-0] | 22, 22 [21-22] |
| single-lost-outcome | both loads | 0, 0 [0-0] | 0, 0 [0-1] | 0, 0 [0-1] | 0, 0 [0-0] |
| consumer-held-request | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [7-14] |
| malformed-message | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 1 [0-3] |
| component-level | both loads | 16, 20 [11-25] | 0, 2.5 [0-7] | 3, 3 [0-7] | 12, 12 [8-19] |
| item-level | both loads | 1, 1 [0-3] | 0, 0 [0-1] | 0, 0 [0-1] | 74, 75.5 [69-82] |
| item-level without the malformed message | both loads | 1, 1 [0-3] | 0, 0 [0-1] | 0, 0 [0-1] | 74, 75 [68-82] |
| four outbox item faults | both loads | 1, 1 [0-3] | 0, 0 [0-1] | 0, 0 [0-1] | 63, 63 [61-69] |

### Alarms outside the detection window: single forest, plain

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 2 [0-4] |
| broker-unavailable | reliability alone | 0 [0-0] | 0 [0-0] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-0] |
| content-db-lock | conventional | 0 [0-0] | 1 [0-2] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-0] |
| content-db-lock | extension | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | conventional | 0 [0-0] | 0 [0-1] |
| media-pod-replacement | reliability alone | 0 [0-0] | 0 [0-0] |
| media-pod-replacement | extension | 0 [0-0] | 0 [0-1] |
| content-media-packet-drop | conventional | 0 [0-1] | 0 [0-1] |
| content-media-packet-drop | reliability alone | 0 [0-0] | 0 [0-0] |
| content-media-packet-drop | extension | 0 [0-1] | 0 [0-0] |
| held-reply | conventional | 0 [0-0] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 0 [0-0] |
| held-reply | extension | 0 [0-0] | 0 [0-0] |
| single-lost-reply | conventional | 0 [0-0] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 2 [0-5] |
| single-lost-reply | extension | 0 [0-0] | 0 [0-0] |
| held-outcome | conventional | 0 [0-0] | 0 [0-1] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 0 [0-0] | 0 [0-0] |
| single-lost-outcome | conventional | 0 [0-0] | 0 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 15.5 [10-21] |
| single-lost-outcome | extension | 0 [0-0] | 2 [1-3] |
| consumer-held-request | conventional | 0 [0-0] | 0.5 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 0 [0-0] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 0 [0-1] | 3 [1-6] |
| component-level | reliability alone | 0 [0-0] | 0 [0-0] |
| component-level | extension | 0 [0-1] | 1 [0-2] |
| item-level | conventional | 0 [0-0] | 0.5 [0-5] |
| item-level | reliability alone | 0 [0-0] | 17.5 [11-22] |
| item-level | extension | 0 [0-0] | 2.5 [1-4] |
| item-level without the malformed message | conventional | 0 [0-0] | 0.5 [0-5] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 17.5 [11-22] |
| item-level without the malformed message | extension | 0 [0-0] | 2.5 [1-4] |
| four outbox item faults | conventional | 0 [0-0] | 0 [0-4] |
| four outbox item faults | reliability alone | 0 [0-0] | 17.5 [11-22] |
| four outbox item faults | extension | 0 [0-0] | 2 [1-3] |

## Detection: forest, two-largest, own two rows

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 1 [0-1] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [10-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 12 [12-12] of 12 | 10 [10-10] of 12 |
| malformed-message | L1 | 8 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 25 [24-25] of 48 | 46 [45-47] of 48 |
| item-level | L1 | 53.5 [36-60] of 72 | 72 [72-72] of 72 | 69 [67-70] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 60 [60-60] of 60 | 57 [55-58] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 48 [48-48] of 48 | 47 [45-48] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 0.5 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| malformed-message | L2 | 5 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 29 [25-36] of 72 | 72 [72-72] of 72 | 72 [72-72] of 72 |
| item-level without the malformed message | L2 | 24 [20-30] of 60 | 60 [60-60] of 60 | 60 [60-60] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 48 [48-48] of 48 | 48 [48-48] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 1 [0-1] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [22-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| held-outcome | both loads | 8.5 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 24 [24-24] of 24 | 22 [22-22] of 24 |
| malformed-message | both loads | 14 [8-18] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 49 [48-49] of 96 | 94 [93-95] of 96 |
| item-level | both loads | 83 [66-96] of 144 | 144 [144-144] of 144 | 141 [139-142] of 144 |
| item-level without the malformed message | both loads | 68.5 [50-78] of 120 | 120 [120-120] of 120 | 117 [115-118] of 120 |
| four outbox item faults | both loads | 52.5 [35-61] of 96 | 96 [96-96] of 96 | 95 [93-96] of 96 |

### Extension against its parts: forest, two-largest, own two rows

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 10 [10-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 1, 1 [0-1] | 10, 11 [10-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 2, 2.5 [1-9] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | L1 | 2, 4 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 1, 1 [0-1] | 20, 21 [20-23] | 0, 0 [0-0] |
| item-level | L1 | 12, 15.5 [8-32] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | L1 | 10, 11 [6-29] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | L1 | 10, 11 [6-28] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11.5 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 5, 5 [3-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| malformed-message | L2 | 6, 7 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 40, 43 [36-47] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 34, 36 [30-40] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| four outbox item faults | L2 | 29, 30.5 [26-34] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 1, 1 [0-1] | 22, 23 [22-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4.5 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14.5 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 7, 8 [4-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 6 [4-7] | 0, 0 [0-0] | 0, 0 [0-0] | 2, 2 [2-2] |
| malformed-message | both loads | 8, 10 [6-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 1, 1 [0-1] | 44, 45 [44-47] | 0, 0 [0-0] |
| item-level | both loads | 52, 57.5 [44-76] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| item-level without the malformed message | both loads | 44, 48 [38-68] | 0, 0 [0-0] | 0, 0 [0-0] | 3, 3 [2-5] |
| four outbox item faults | both loads | 39, 42 [34-61] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, two-largest, own two rows

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0.5 [0-1] |
| broker-unavailable | extension | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-1] |
| content-db-lock | extension | 0 [0-0] | 0.5 [0-2] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 1 [0-2] |
| media-pod-replacement | extension | 1 [1-1] | 3 [1-4] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | reliability alone | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-2] | 0 [0-0] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 1 [0-2] |
| held-reply | extension | 0 [0-1] | 1 [0-2] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 0 [0-1] |
| single-lost-reply | extension | 0 [0-1] | 0 [0-1] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 1 [0-2] |
| single-lost-outcome | conventional | 0 [0-0] | 1 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| single-lost-outcome | extension | 0 [0-0] | 0 [0-0] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-0] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-1] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 1 [0-1] | 1.5 [1-3] |
| component-level | extension | 2 [1-3] | 3.5 [1-6] |
| item-level | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level | reliability alone | 0 [0-0] | 1 [0-3] |
| item-level | extension | 3 [2-5] | 2.5 [0-6] |
| item-level without the malformed message | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 1 [0-3] |
| item-level without the malformed message | extension | 3 [2-5] | 2.5 [0-6] |
| four outbox item faults | conventional | 1 [0-3] | 2.5 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 1 [0-3] |
| four outbox item faults | extension | 1 [0-3] | 1.5 [0-5] |

## Detection: forest, plain, own two rows

| Fault or category | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| broker-unavailable | L1 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L1 | 12 [11-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L1 | 11 [11-11] of 12 | 0 [0-0] of 12 | 11 [11-11] of 12 |
| content-media-packet-drop | L1 | 11 [11-12] of 12 | 0 [0-0] of 12 | 11 [11-12] of 12 |
| held-reply | L1 | 6.5 [2-8] of 12 | 12 [12-12] of 12 | 12 [11-12] of 12 |
| single-lost-reply | L1 | 12 [9-12] of 12 | 8 [4-12] of 12 | 12 [10-12] of 12 |
| held-outcome | L1 | 8 [2-10] of 12 | 12 [12-12] of 12 | 11 [10-12] of 12 |
| single-lost-outcome | L1 | 9.5 [3-11] of 12 | 0 [0-0] of 12 | 9.5 [3-11] of 12 |
| consumer-held-request | L1 | 10 [9-10] of 12 | 1 [1-3] of 12 | 10 [9-10] of 12 |
| malformed-message | L1 | 8 [5-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L1 | 46 [45-47] of 48 | 24 [24-24] of 48 | 46 [46-47] of 48 |
| item-level | L1 | 53.5 [36-60] of 72 | 45 [41-51] of 72 | 66 [58-67] of 72 |
| item-level without the malformed message | L1 | 46 [27-49] of 60 | 33 [29-39] of 60 | 54 [46-55] of 60 |
| four outbox item faults | L1 | 36 [18-39] of 48 | 32 [28-36] of 48 | 44 [37-45] of 48 |
| broker-unavailable | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| content-db-lock | L2 | 12 [12-12] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| media-pod-replacement | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| content-media-packet-drop | L2 | 12 [12-12] of 12 | 0 [0-0] of 12 | 12 [12-12] of 12 |
| held-reply | L2 | 2 [2-3] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-reply | L2 | 8 [5-10] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| held-outcome | L2 | 0.5 [0-2] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| single-lost-outcome | L2 | 7 [5-9] of 12 | 0 [0-0] of 12 | 7 [5-9] of 12 |
| consumer-held-request | L2 | 7 [5-8] of 12 | 11 [9-12] of 12 | 12 [11-12] of 12 |
| malformed-message | L2 | 5 [1-11] of 12 | 12 [12-12] of 12 | 12 [12-12] of 12 |
| component-level | L2 | 48 [48-48] of 48 | 24 [24-24] of 48 | 48 [48-48] of 48 |
| item-level | L2 | 29 [25-36] of 72 | 59 [57-60] of 72 | 67 [65-69] of 72 |
| item-level without the malformed message | L2 | 24 [20-30] of 60 | 47 [45-48] of 60 | 55 [53-57] of 60 |
| four outbox item faults | L2 | 17.5 [14-22] of 48 | 36 [36-36] of 48 | 43 [41-45] of 48 |
| broker-unavailable | both loads | 24 [24-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| content-db-lock | both loads | 24 [23-24] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| media-pod-replacement | both loads | 23 [23-23] of 24 | 0 [0-0] of 24 | 23 [23-23] of 24 |
| content-media-packet-drop | both loads | 23 [23-24] of 24 | 0 [0-0] of 24 | 23 [23-24] of 24 |
| held-reply | both loads | 9 [4-10] of 24 | 24 [24-24] of 24 | 24 [23-24] of 24 |
| single-lost-reply | both loads | 19.5 [17-22] of 24 | 20 [16-24] of 24 | 24 [22-24] of 24 |
| held-outcome | both loads | 8.5 [3-11] of 24 | 24 [24-24] of 24 | 23 [22-24] of 24 |
| single-lost-outcome | both loads | 16 [8-20] of 24 | 0 [0-0] of 24 | 16 [8-20] of 24 |
| consumer-held-request | both loads | 16 [15-18] of 24 | 12 [10-14] of 24 | 22 [20-22] of 24 |
| malformed-message | both loads | 14 [8-18] of 24 | 24 [24-24] of 24 | 24 [24-24] of 24 |
| component-level | both loads | 94 [93-95] of 96 | 48 [48-48] of 96 | 94 [94-95] of 96 |
| item-level | both loads | 83 [66-96] of 144 | 104 [98-110] of 144 | 132.5 [124-136] of 144 |
| item-level without the malformed message | both loads | 68.5 [50-78] of 120 | 80 [74-86] of 120 | 108.5 [100-112] of 120 |
| four outbox item faults | both loads | 52.5 [35-61] of 96 | 68 [64-72] of 96 | 87 [79-90] of 96 |

### Extension against its parts: forest, plain, own two rows

Runs that the extension detects and the part does not (added), and the reverse (lost). Forests: counts of the verdict over the configurations, then the median per configuration [smallest-largest].

| Fault or category | Workload | Added over conventional | Lost against conventional | Added over reliability alone | Lost against reliability alone |
|---|---|---|---|---|---|
| broker-unavailable | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-11] | 0, 0 [0-0] |
| content-media-packet-drop | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 11, 11 [11-12] | 0, 0 [0-0] |
| held-reply | L1 | 5, 5 [3-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | L1 | 0, 0 [0-3] | 0, 0 [0-0] | 3, 3 [0-8] | 0, 0 [0-1] |
| held-outcome | L1 | 3, 3 [1-8] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 10, 9.5 [3-11] | 0, 0 [0-0] |
| consumer-held-request | L1 | 0, 0 [0-0] | 0, 0 [0-0] | 9, 9 [8-9] | 0, 0 [0-1] |
| malformed-message | L1 | 2, 4 [0-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L1 | 0, 0 [0-1] | 0, 0 [0-0] | 22, 22 [22-23] | 0, 0 [0-0] |
| item-level | L1 | 10, 13 [7-24] | 0, 0 [0-0] | 22, 20.5 [13-27] | 1, 1.5 [0-3] |
| item-level without the malformed message | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 22, 20.5 [13-27] | 1, 1.5 [0-3] |
| four outbox item faults | L1 | 8, 8 [4-19] | 0, 0 [0-0] | 13, 12 [5-18] | 1, 1 [0-3] |
| broker-unavailable | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| content-media-packet-drop | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 12, 12 [12-12] | 0, 0 [0-0] |
| held-reply | L2 | 10, 10 [9-10] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-reply | L2 | 3, 4 [2-7] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| held-outcome | L2 | 11, 11.5 [10-12] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| single-lost-outcome | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| consumer-held-request | L2 | 5, 5 [4-7] | 0, 0 [0-0] | 0, 0.5 [0-2] | 0, 0 [0-0] |
| malformed-message | L2 | 6, 7 [1-11] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | L2 | 0, 0 [0-0] | 0, 0 [0-0] | 24, 24 [24-24] | 0, 0 [0-0] |
| item-level | L2 | 35, 37 [31-42] | 0, 0 [0-0] | 7, 8 [6-10] | 0, 0 [0-0] |
| item-level without the malformed message | L2 | 29, 30.5 [27-35] | 0, 0 [0-0] | 7, 8 [6-10] | 0, 0 [0-0] |
| four outbox item faults | L2 | 24, 26 [23-29] | 0, 0 [0-0] | 7, 7 [5-9] | 0, 0 [0-0] |
| broker-unavailable | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| content-db-lock | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| media-pod-replacement | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-23] | 0, 0 [0-0] |
| content-media-packet-drop | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 23, 23 [23-24] | 0, 0 [0-0] |
| held-reply | both loads | 15, 15 [13-20] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-1] |
| single-lost-reply | both loads | 3, 4 [2-7] | 0, 0 [0-0] | 3, 3 [0-8] | 0, 0 [0-1] |
| held-outcome | both loads | 14, 14.5 [12-19] | 0, 0 [0-0] | 0, 0 [0-0] | 1, 1 [0-2] |
| single-lost-outcome | both loads | 0, 0 [0-0] | 0, 0 [0-0] | 17, 16 [8-20] | 0, 0 [0-0] |
| consumer-held-request | both loads | 5, 5 [4-7] | 0, 0 [0-0] | 9, 9 [8-11] | 0, 0 [0-1] |
| malformed-message | both loads | 8, 10 [6-16] | 0, 0 [0-0] | 0, 0 [0-0] | 0, 0 [0-0] |
| component-level | both loads | 0, 0 [0-1] | 0, 0 [0-0] | 46, 46 [46-47] | 0, 0 [0-0] |
| item-level | both loads | 45, 50 [40-60] | 0, 0 [0-0] | 29, 29 [21-35] | 1, 1.5 [0-3] |
| item-level without the malformed message | both loads | 37, 40 [34-50] | 0, 0 [0-0] | 29, 29 [21-35] | 1, 1.5 [0-3] |
| four outbox item faults | both loads | 32, 34 [29-44] | 0, 0 [0-0] | 20, 19.5 [12-24] | 1, 1 [0-3] |

### Alarms outside the detection window: forest, plain, own two rows

Alarms that open between the injection request and the onset (armed interval), and alarms that open after the 60 s window, in fault runs of both workloads.

| Fault or category | Arm | In the armed interval | After the window |
|---|---|---|---|
| broker-unavailable | conventional | 0 [0-0] | 0 [0-0] |
| broker-unavailable | reliability alone | 0 [0-0] | 0 [0-1] |
| broker-unavailable | extension | 0 [0-0] | 0 [0-1] |
| content-db-lock | conventional | 0 [0-0] | 0.5 [0-1] |
| content-db-lock | reliability alone | 0 [0-0] | 0 [0-0] |
| content-db-lock | extension | 0 [0-0] | 0.5 [0-1] |
| media-pod-replacement | conventional | 1 [1-1] | 2 [0-2] |
| media-pod-replacement | reliability alone | 0 [0-0] | 0 [0-0] |
| media-pod-replacement | extension | 1 [1-1] | 2 [0-2] |
| content-media-packet-drop | conventional | 1 [0-1] | 0 [0-0] |
| content-media-packet-drop | reliability alone | 0 [0-0] | 0 [0-0] |
| content-media-packet-drop | extension | 1 [0-1] | 0 [0-0] |
| held-reply | conventional | 0 [0-1] | 0 [0-1] |
| held-reply | reliability alone | 0 [0-0] | 0 [0-0] |
| held-reply | extension | 0 [0-1] | 0 [0-1] |
| single-lost-reply | conventional | 0 [0-1] | 0 [0-0] |
| single-lost-reply | reliability alone | 0 [0-0] | 4 [0-8] |
| single-lost-reply | extension | 0 [0-1] | 4 [0-8] |
| held-outcome | conventional | 1 [0-2] | 1 [0-2] |
| held-outcome | reliability alone | 0 [0-0] | 0 [0-0] |
| held-outcome | extension | 1 [0-2] | 1 [0-2] |
| single-lost-outcome | conventional | 0 [0-0] | 1 [0-2] |
| single-lost-outcome | reliability alone | 0 [0-0] | 16.5 [10-23] |
| single-lost-outcome | extension | 0 [0-0] | 18 [11-25] |
| consumer-held-request | conventional | 2 [2-2] | 1 [0-1] |
| consumer-held-request | reliability alone | 0 [0-0] | 0 [0-1] |
| consumer-held-request | extension | 2 [2-2] | 1 [0-2] |
| malformed-message | conventional | 0 [0-0] | 0 [0-0] |
| malformed-message | reliability alone | 0 [0-0] | 0 [0-0] |
| malformed-message | extension | 0 [0-0] | 0 [0-0] |
| component-level | conventional | 2 [1-2] | 2 [0-3] |
| component-level | reliability alone | 0 [0-0] | 0 [0-1] |
| component-level | extension | 2 [1-2] | 2 [0-3] |
| item-level | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level | reliability alone | 0 [0-0] | 20 [15-25] |
| item-level | extension | 3 [2-5] | 23.5 [15-31] |
| item-level without the malformed message | conventional | 3 [2-5] | 3.5 [0-6] |
| item-level without the malformed message | reliability alone | 0 [0-0] | 20 [15-25] |
| item-level without the malformed message | extension | 3 [2-5] | 23.5 [15-31] |
| four outbox item faults | conventional | 1 [0-3] | 2.5 [0-5] |
| four outbox item faults | reliability alone | 0 [0-0] | 20 [15-25] |
| four outbox item faults | extension | 1 [0-3] | 22.5 [15-30] |

## False alarms in fault-free time

Thresholds: alarms, hours, rate per hour with the exact Poisson 95% interval (with no alarm, the one-sided bound 3.00/T). Forests: alarms per configuration, median [smallest-largest].

| Detector | Arm | Workload | False alarms | Hours | Rate per hour |
|---|---|---|---|---|---|
| thresholds | conventional | L1 | 3 | 10.81 | 0.28 [0.06, 0.81] (two-sided, exact) |
| thresholds | conventional | L2 | 1 | 10.80 | 0.09 [0.00, 0.52] (two-sided, exact) |
| thresholds | conventional | all loads | 4 | 21.61 | 0.19 [0.05, 0.47] (two-sided, exact) |
| thresholds | reliability alone | L1 | 0 | 10.81 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds | reliability alone | L2 | 0 | 10.80 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds | reliability alone | all loads | 0 | 21.61 | 0.00 [0.00, 0.14] (one-sided, 3.00/T) |
| thresholds | extension | L1 | 3 | 10.81 | 0.28 [0.06, 0.81] (two-sided, exact) |
| thresholds | extension | L2 | 1 | 10.80 | 0.09 [0.00, 0.52] (two-sided, exact) |
| thresholds | extension | all loads | 4 | 21.61 | 0.19 [0.05, 0.47] (two-sided, exact) |
| thresholds, node CPU limit variant | conventional | L1 | 5 | 10.81 | 0.46 [0.15, 1.08] (two-sided, exact) |
| thresholds, node CPU limit variant | conventional | L2 | 2 | 10.80 | 0.19 [0.02, 0.67] (two-sided, exact) |
| thresholds, node CPU limit variant | conventional | all loads | 7 | 21.61 | 0.32 [0.13, 0.67] (two-sided, exact) |
| thresholds, node CPU limit variant | reliability alone | L1 | 0 | 10.81 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds, node CPU limit variant | reliability alone | L2 | 0 | 10.80 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds, node CPU limit variant | reliability alone | all loads | 0 | 21.61 | 0.00 [0.00, 0.14] (one-sided, 3.00/T) |
| thresholds, node CPU limit variant | extension | L1 | 5 | 10.81 | 0.46 [0.15, 1.08] (two-sided, exact) |
| thresholds, node CPU limit variant | extension | L2 | 2 | 10.80 | 0.19 [0.02, 0.67] (two-sided, exact) |
| thresholds, node CPU limit variant | extension | all loads | 7 | 21.61 | 0.32 [0.13, 0.67] (two-sided, exact) |
| thresholds, flow balance variant | conventional | L1 | 3 | 10.81 | 0.28 [0.06, 0.81] (two-sided, exact) |
| thresholds, flow balance variant | conventional | L2 | 1 | 10.80 | 0.09 [0.00, 0.52] (two-sided, exact) |
| thresholds, flow balance variant | conventional | all loads | 4 | 21.61 | 0.19 [0.05, 0.47] (two-sided, exact) |
| thresholds, flow balance variant | reliability alone | L1 | 0 | 10.81 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds, flow balance variant | reliability alone | L2 | 0 | 10.80 | 0.00 [0.00, 0.28] (one-sided, 3.00/T) |
| thresholds, flow balance variant | reliability alone | all loads | 0 | 21.61 | 0.00 [0.00, 0.14] (one-sided, 3.00/T) |
| thresholds, flow balance variant | extension | L1 | 3 | 10.81 | 0.28 [0.06, 0.81] (two-sided, exact) |
| thresholds, flow balance variant | extension | L2 | 1 | 10.80 | 0.09 [0.00, 0.52] (two-sided, exact) |
| thresholds, flow balance variant | extension | all loads | 4 | 21.61 | 0.19 [0.05, 0.47] (two-sided, exact) |
| forest, two-largest | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, two-largest | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest | conventional | all loads | 9 [6-12] | 21.61 | - |
| forest, two-largest | reliability alone | L1 | 3 [2-6] | 10.81 | - |
| forest, two-largest | reliability alone | L2 | 0 [0-0] | 10.80 | - |
| forest, two-largest | reliability alone | all loads | 3 [2-6] | 21.61 | - |
| forest, two-largest | extension | L1 | 10 [8-13] | 10.81 | - |
| forest, two-largest | extension | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest | extension | all loads | 12 [9-15] | 21.61 | - |
| forest, plain | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, plain | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, plain | conventional | all loads | 9 [6-12] | 21.61 | - |
| forest, plain | reliability alone | L1 | 1 [0-1] | 10.81 | - |
| forest, plain | reliability alone | L2 | 0 [0-1] | 10.80 | - |
| forest, plain | reliability alone | all loads | 1 [0-2] | 21.61 | - |
| forest, plain | extension | L1 | 8 [6-10] | 10.81 | - |
| forest, plain | extension | L2 | 2 [1-5] | 10.80 | - |
| forest, plain | extension | all loads | 10 [7-13] | 21.61 | - |
| forest, two-largest, not scored | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, two-largest, not scored | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest, not scored | conventional | all loads | 10 [6-13] | 21.61 | - |
| forest, two-largest, not scored | reliability alone | L1 | 2.5 [1-7] | 10.81 | - |
| forest, two-largest, not scored | reliability alone | L2 | 0 [0-0] | 10.80 | - |
| forest, two-largest, not scored | reliability alone | all loads | 2.5 [1-7] | 21.61 | - |
| forest, two-largest, not scored | extension | L1 | 10 [8-14] | 10.81 | - |
| forest, two-largest, not scored | extension | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest, not scored | extension | all loads | 12.5 [9-16] | 21.61 | - |
| forest, plain, not scored | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, plain, not scored | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, plain, not scored | conventional | all loads | 10 [6-13] | 21.61 | - |
| forest, plain, not scored | reliability alone | L1 | 0.5 [0-1] | 10.81 | - |
| forest, plain, not scored | reliability alone | L2 | 0 [0-2] | 10.80 | - |
| forest, plain, not scored | reliability alone | all loads | 1 [0-2] | 21.61 | - |
| forest, plain, not scored | extension | L1 | 8 [6-10] | 10.81 | - |
| forest, plain, not scored | extension | L2 | 2 [1-7] | 10.80 | - |
| forest, plain, not scored | extension | all loads | 10.5 [7-14] | 21.61 | - |
| single forest, two-largest | conventional | L1 | 5 [4-6] | 10.81 | - |
| single forest, two-largest | conventional | L2 | 1 [1-3] | 10.80 | - |
| single forest, two-largest | conventional | all loads | 6 [5-8] | 21.61 | - |
| single forest, two-largest | reliability alone | L1 | 3 [1-5] | 10.81 | - |
| single forest, two-largest | reliability alone | L2 | 0 [0-0] | 10.80 | - |
| single forest, two-largest | reliability alone | all loads | 3 [1-5] | 21.61 | - |
| single forest, two-largest | extension | L1 | 5 [4-6] | 10.81 | - |
| single forest, two-largest | extension | L2 | 1 [1-4] | 10.80 | - |
| single forest, two-largest | extension | all loads | 6 [5-9] | 21.61 | - |
| single forest, plain | conventional | L1 | 5 [4-6] | 10.81 | - |
| single forest, plain | conventional | L2 | 1 [1-3] | 10.80 | - |
| single forest, plain | conventional | all loads | 6 [5-8] | 21.61 | - |
| single forest, plain | reliability alone | L1 | 1 [0-1] | 10.81 | - |
| single forest, plain | reliability alone | L2 | 0 [0-0] | 10.80 | - |
| single forest, plain | reliability alone | all loads | 1 [0-1] | 21.61 | - |
| single forest, plain | extension | L1 | 5 [4-6] | 10.81 | - |
| single forest, plain | extension | L2 | 1 [1-1] | 10.80 | - |
| single forest, plain | extension | all loads | 6 [5-7] | 21.61 | - |
| forest, two-largest, own two rows | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, two-largest, own two rows | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest, own two rows | conventional | all loads | 9 [6-12] | 21.61 | - |
| forest, two-largest, own two rows | reliability alone | L1 | 3 [2-6] | 10.81 | - |
| forest, two-largest, own two rows | reliability alone | L2 | 0 [0-0] | 10.80 | - |
| forest, two-largest, own two rows | reliability alone | all loads | 3 [2-6] | 21.61 | - |
| forest, two-largest, own two rows | extension | L1 | 10 [8-13] | 10.81 | - |
| forest, two-largest, own two rows | extension | L2 | 2 [1-5] | 10.80 | - |
| forest, two-largest, own two rows | extension | all loads | 12 [9-15] | 21.61 | - |
| forest, plain, own two rows | conventional | L1 | 7.5 [5-9] | 10.81 | - |
| forest, plain, own two rows | conventional | L2 | 2 [1-5] | 10.80 | - |
| forest, plain, own two rows | conventional | all loads | 9 [6-12] | 21.61 | - |
| forest, plain, own two rows | reliability alone | L1 | 1 [0-1] | 10.81 | - |
| forest, plain, own two rows | reliability alone | L2 | 0 [0-1] | 10.80 | - |
| forest, plain, own two rows | reliability alone | all loads | 1 [0-2] | 21.61 | - |
| forest, plain, own two rows | extension | L1 | 8 [6-10] | 10.81 | - |
| forest, plain, own two rows | extension | L2 | 2 [1-5] | 10.80 | - |
| forest, plain, own two rows | extension | all loads | 10 [7-13] | 21.61 | - |

## Traffic bursts with an alarm

| Detector | Workload | Conventional | Reliability alone | Extension |
|---|---|---|---|---|
| thresholds | L1 | 1 of 12 | 0 of 12 | 1 of 12 |
| thresholds | L2 | 7 of 12 | 0 of 12 | 7 of 12 |
| thresholds | both loads | 8 of 24 | 0 of 24 | 8 of 24 |
| thresholds, node CPU limit variant | L1 | 1 of 12 | 0 of 12 | 1 of 12 |
| thresholds, node CPU limit variant | L2 | 7 of 12 | 0 of 12 | 7 of 12 |
| thresholds, node CPU limit variant | both loads | 8 of 24 | 0 of 24 | 8 of 24 |
| thresholds, flow balance variant | L1 | 1 of 12 | 0 of 12 | 1 of 12 |
| thresholds, flow balance variant | L2 | 7 of 12 | 0 of 12 | 7 of 12 |
| thresholds, flow balance variant | both loads | 8 of 24 | 0 of 24 | 8 of 24 |
| forest, two-largest | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, two-largest | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, two-largest | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
| forest, plain | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, plain | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, plain | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
| forest, two-largest, not scored | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, two-largest, not scored | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, two-largest, not scored | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
| forest, plain, not scored | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, plain, not scored | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, plain, not scored | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
| single forest, two-largest | L1 | 4 [4-4] of 12 | 0 [0-0] of 12 | 4 [4-5] of 12 |
| single forest, two-largest | L2 | 8 [7-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| single forest, two-largest | both loads | 12 [11-13] of 24 | 0 [0-0] of 24 | 13 [12-14] of 24 |
| single forest, plain | L1 | 4 [4-4] of 12 | 0 [0-0] of 12 | 4 [3-6] of 12 |
| single forest, plain | L2 | 8 [7-9] of 12 | 0 [0-0] of 12 | 8 [7-9] of 12 |
| single forest, plain | both loads | 12 [11-13] of 24 | 0 [0-0] of 24 | 13 [11-14] of 24 |
| forest, two-largest, own two rows | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, two-largest, own two rows | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, two-largest, own two rows | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
| forest, plain, own two rows | L1 | 4.5 [4-6] of 12 | 0 [0-0] of 12 | 4.5 [4-6] of 12 |
| forest, plain, own two rows | L2 | 9 [8-9] of 12 | 0 [0-0] of 12 | 9 [8-9] of 12 |
| forest, plain, own two rows | both loads | 13.5 [12-15] of 24 | 0 [0-0] of 24 | 13.5 [12-15] of 24 |
