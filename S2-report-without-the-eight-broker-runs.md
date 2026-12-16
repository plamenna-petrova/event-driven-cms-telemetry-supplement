Sensitivity analysis: the 8 runs with a recorded read-model divergence are left out.

Runs tested: 280 in blocks [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]. Fault-free time: fault-free runs 11.61 h, before the onset 9.69 h, all fault-free time 21.30 h
Missing rows: none, analysis windows not ending with the load: 0, read model not verified: 0 runs

== Detection: thresholds (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11/11 (5.8 s, 3.0-9.0) | 11/11 (10.5 s, 5.5-13.0) | 11/11 (5.8 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 3/12 (10.7 s, 10.6-15.4) | 0/12 | 3/12 (10.7 s, 10.6-15.4) |
| content-media-packet-drop | L1 | 12/12 (25.9 s, 18.9-36.3) | 0/12 | 12/12 (25.9 s, 18.9-36.3) |
| held-reply | L1 | 0/12 | 12/12 (17.9 s, 14.0-22.0) | 12/12 (17.9 s, 14.0-22.0) |
| single-lost-reply | L1 | 0/12 | 12/12 (16.7 s, 13.7-20.7) | 12/12 (16.7 s, 13.7-20.7) |
| held-outcome | L1 | 0/12 | 12/12 (16.4 s, 13.7-19.8) | 12/12 (16.4 s, 13.7-19.8) |
| single-lost-outcome | L1 | 0/12 | 12/12 (16.7 s, 13.0-22.5) | 12/12 (16.7 s, 13.0-22.5) |
| consumer-held-request | L1 | 12/12 (18.8 s, 14.4-21.2) | 12/12 (18.7 s, 14.6-20.1) | 12/12 (18.2 s, 14.4-20.1) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 38/47 (22.6 s, 3.0-52.8) | 23/47 (11.7 s, 5.5-20.8) | 38/47 (12.6 s, 3.0-36.3) |
| item-level | L1 | 24/72 (14.3 s, 6.8-21.2) | 72/72 (17.6 s, 13.0-22.5) | 72/72 (16.5 s, 6.8-22.5) |
| item-level without the malformed message | L1 | 12/60 (18.8 s, 14.4-21.2) | 60/60 (17.4 s, 13.0-22.5) | 60/60 (17.2 s, 13.0-22.5) |
| four outbox item faults | L1 | 0/48 | 48/48 (16.8 s, 13.0-22.5) | 48/48 (16.8 s, 13.0-22.5) |
| broker-unavailable | L2 | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 6/12 (12.6 s, 8.7-15.2) | 0/12 | 6/12 (12.6 s, 8.7-15.2) |
| content-media-packet-drop | L2 | 12/12 (26.1 s, 18.8-34.2) | 0/12 | 12/12 (26.1 s, 18.8-34.2) |
| held-reply | L2 | 0/12 | 12/12 (17.5 s, 14.9-20.4) | 12/12 (17.5 s, 14.9-20.4) |
| single-lost-reply | L2 | 0/12 | 12/12 (18.2 s, 13.4-21.1) | 12/12 (18.2 s, 13.4-21.1) |
| held-outcome | L2 | 0/12 | 12/12 (17.0 s, 14.6-20.5) | 12/12 (17.0 s, 14.6-20.5) |
| single-lost-outcome | L2 | 0/12 | 12/12 (18.3 s, 13.6-21.5) | 12/12 (18.3 s, 13.6-21.5) |
| consumer-held-request | L2 | 12/12 (17.8 s, 14.8-22.5) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (17.2 s, 14.4-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 35/41 (24.7 s, 6.4-35.6) | 17/41 (11.8 s, 6.4-19.8) | 35/41 (15.2 s, 6.4-34.2) |
| item-level | L2 | 24/72 (12.5 s, 5.7-22.5) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (17.0 s, 5.7-21.5) |
| item-level without the malformed message | L2 | 12/60 (17.8 s, 14.8-22.5) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (17.3 s, 13.4-21.5) |
| four outbox item faults | L2 | 0/48 | 48/48 (17.5 s, 13.4-21.5) | 48/48 (17.5 s, 13.4-21.5) |
| broker-unavailable | both loads | 16/16 (6.9 s, 3.0-10.6) | 16/16 (10.4 s, 5.5-13.0) | 16/16 (6.9 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 9/24 (12.1 s, 8.7-15.4) | 0/24 | 9/24 (12.1 s, 8.7-15.4) |
| content-media-packet-drop | both loads | 24/24 (26.1 s, 18.8-36.3) | 0/24 | 24/24 (26.1 s, 18.8-36.3) |
| held-reply | both loads | 0/24 | 24/24 (17.8 s, 14.0-22.0) | 24/24 (17.8 s, 14.0-22.0) |
| single-lost-reply | both loads | 0/24 | 24/24 (17.0 s, 13.4-21.1) | 24/24 (17.0 s, 13.4-21.1) |
| held-outcome | both loads | 0/24 | 24/24 (16.9 s, 13.7-20.5) | 24/24 (16.9 s, 13.7-20.5) |
| single-lost-outcome | both loads | 0/24 | 24/24 (17.3 s, 13.0-22.5) | 24/24 (17.3 s, 13.0-22.5) |
| consumer-held-request | both loads | 24/24 (18.7 s, 14.4-22.5) | 24/24 (17.6 s, 14.4-22.2) | 24/24 (17.4 s, 14.4-20.1) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 73/88 (24.5 s, 3.0-52.8) | 40/88 (11.8 s, 5.5-20.8) | 73/88 (13.8 s, 3.0-36.3) |
| item-level | both loads | 48/144 (14.3 s, 5.7-22.5) | 144/144 (17.5 s, 13.0-22.5) | 144/144 (16.7 s, 5.7-22.5) |
| item-level without the malformed message | both loads | 24/120 (18.7 s, 14.4-22.5) | 120/120 (17.4 s, 13.0-22.5) | 120/120 (17.3 s, 13.0-22.5) |
| four outbox item faults | both loads | 0/96 | 96/96 (17.1 s, 13.0-22.5) | 96/96 (17.1 s, 13.0-22.5) |

False alarms, all loads, all fault-free time:
  conventional               k=4 in 21.30 h: 0.19/h [0.05, 0.48] (two-sided, exact), runs with an alarm 4 of 280
  reliability alone          k=0 in 21.30 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 280
  extension                  k=4 in 21.30 h: 0.19/h [0.05, 0.48] (two-sided, exact), runs with an alarm 4 of 280
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: thresholds, node CPU limit variant (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11/11 (5.8 s, 3.0-9.0) | 11/11 (10.5 s, 5.5-13.0) | 11/11 (5.8 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 10/12 (7.5 s, 0.7-11.7) | 0/12 | 10/12 (7.5 s, 0.7-11.7) |
| content-media-packet-drop | L1 | 12/12 (9.4 s, 1.9-15.9) | 0/12 | 12/12 (9.4 s, 1.9-15.9) |
| held-reply | L1 | 11/12 (9.9 s, 1.4-18.1) | 12/12 (17.9 s, 14.0-22.0) | 12/12 (10.8 s, 1.4-21.0) |
| single-lost-reply | L1 | 11/12 (8.7 s, 1.5-15.7) | 12/12 (16.7 s, 13.7-20.7) | 11/12 (8.7 s, 1.5-15.7) |
| held-outcome | L1 | 9/12 (7.7 s, 3.3-22.6) | 12/12 (16.4 s, 13.7-19.8) | 10/12 (10.2 s, 3.3-16.2) |
| single-lost-outcome | L1 | 11/12 (17.0 s, 5.4-20.8) | 12/12 (16.7 s, 13.0-22.5) | 12/12 (15.8 s, 5.4-18.4) |
| consumer-held-request | L1 | 10/12 (13.1 s, 6.2-17.7) | 12/12 (18.7 s, 14.6-20.1) | 10/12 (13.1 s, 6.2-17.7) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 45/47 (9.0 s, 0.7-52.8) | 23/47 (11.7 s, 5.5-20.8) | 45/47 (9.0 s, 0.7-20.8) |
| item-level | L1 | 64/72 (10.3 s, 1.4-22.6) | 72/72 (17.6 s, 13.0-22.5) | 67/72 (11.0 s, 1.4-21.0) |
| item-level without the malformed message | L1 | 52/60 (10.2 s, 1.4-22.6) | 60/60 (17.4 s, 13.0-22.5) | 55/60 (11.6 s, 1.4-21.0) |
| four outbox item faults | L1 | 42/48 (10.1 s, 1.4-22.6) | 48/48 (16.8 s, 13.0-22.5) | 45/48 (10.2 s, 1.4-21.0) |
| broker-unavailable | L2 | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 12/12 (10.0 s, 8.0-14.2) | 0/12 | 12/12 (10.0 s, 8.0-14.2) |
| content-media-packet-drop | L2 | 12/12 (12.0 s, 4.7-30.6) | 0/12 | 12/12 (12.0 s, 4.7-30.6) |
| held-reply | L2 | 7/12 (13.4 s, 2.0-18.4) | 12/12 (17.5 s, 14.9-20.4) | 12/12 (15.5 s, 2.0-20.4) |
| single-lost-reply | L2 | 12/12 (12.5 s, 0.9-19.4) | 12/12 (18.2 s, 13.4-21.1) | 12/12 (12.5 s, 0.9-19.4) |
| held-outcome | L2 | 4/12 (16.5 s, 12.1-19.2) | 12/12 (17.0 s, 14.6-20.5) | 12/12 (16.9 s, 12.1-20.5) |
| single-lost-outcome | L2 | 11/12 (15.1 s, 1.5-20.7) | 12/12 (18.3 s, 13.6-21.5) | 12/12 (14.2 s, 1.5-18.4) |
| consumer-held-request | L2 | 12/12 (16.9 s, 7.3-19.7) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (16.1 s, 7.3-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 41/41 (12.1 s, 4.7-35.6) | 17/41 (11.8 s, 6.4-19.8) | 41/41 (10.9 s, 4.7-30.6) |
| item-level | L2 | 58/72 (13.4 s, 0.9-20.7) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (14.5 s, 0.9-20.5) |
| item-level without the malformed message | L2 | 46/60 (15.4 s, 0.9-20.7) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (15.4 s, 0.9-20.5) |
| four outbox item faults | L2 | 34/48 (14.5 s, 0.9-20.7) | 48/48 (17.5 s, 13.4-21.5) | 48/48 (15.0 s, 0.9-20.5) |
| broker-unavailable | both loads | 16/16 (6.9 s, 3.0-10.6) | 16/16 (10.4 s, 5.5-13.0) | 16/16 (6.9 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 22/24 (9.7 s, 0.7-14.2) | 0/24 | 22/24 (9.7 s, 0.7-14.2) |
| content-media-packet-drop | both loads | 24/24 (10.0 s, 1.9-30.6) | 0/24 | 24/24 (10.0 s, 1.9-30.6) |
| held-reply | both loads | 18/24 (12.0 s, 1.4-18.4) | 24/24 (17.8 s, 14.0-22.0) | 24/24 (14.0 s, 1.4-21.0) |
| single-lost-reply | both loads | 23/24 (10.1 s, 0.9-19.4) | 24/24 (17.0 s, 13.4-21.1) | 23/24 (10.1 s, 0.9-19.4) |
| held-outcome | both loads | 13/24 (15.0 s, 3.3-22.6) | 24/24 (16.9 s, 13.7-20.5) | 22/24 (15.5 s, 3.3-20.5) |
| single-lost-outcome | both loads | 22/24 (16.4 s, 1.5-20.8) | 24/24 (17.3 s, 13.0-22.5) | 24/24 (14.4 s, 1.5-18.4) |
| consumer-held-request | both loads | 22/24 (14.9 s, 6.2-19.7) | 24/24 (17.6 s, 14.4-22.2) | 22/24 (14.6 s, 6.2-19.7) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 86/88 (10.5 s, 0.7-52.8) | 40/88 (11.8 s, 5.5-20.8) | 86/88 (10.4 s, 0.7-30.6) |
| item-level | both loads | 122/144 (11.7 s, 0.9-22.6) | 144/144 (17.5 s, 13.0-22.5) | 139/144 (13.0 s, 0.9-21.0) |
| item-level without the malformed message | both loads | 98/120 (13.4 s, 0.9-22.6) | 120/120 (17.4 s, 13.0-22.5) | 115/120 (14.3 s, 0.9-21.0) |
| four outbox item faults | both loads | 76/96 (12.2 s, 0.9-22.6) | 96/96 (17.1 s, 13.0-22.5) | 93/96 (14.1 s, 0.9-21.0) |

False alarms, all loads, all fault-free time:
  conventional               k=7 in 21.30 h: 0.33/h [0.13, 0.68] (two-sided, exact), runs with an alarm 7 of 280
  reliability alone          k=0 in 21.30 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 280
  extension                  k=7 in 21.30 h: 0.33/h [0.13, 0.68] (two-sided, exact), runs with an alarm 7 of 280
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: thresholds, flow balance variant (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11/11 (5.8 s, 3.0-9.0) | 11/11 (10.5 s, 5.5-13.0) | 11/11 (5.8 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 3/12 (10.7 s, 10.6-15.4) | 0/12 | 3/12 (10.7 s, 10.6-15.4) |
| content-media-packet-drop | L1 | 12/12 (25.9 s, 18.9-36.3) | 0/12 | 12/12 (25.9 s, 18.9-36.3) |
| held-reply | L1 | 0/12 | 12/12 (17.9 s, 14.0-22.0) | 12/12 (17.9 s, 14.0-22.0) |
| single-lost-reply | L1 | 0/12 | 12/12 (16.7 s, 13.7-20.7) | 12/12 (16.7 s, 13.7-20.7) |
| held-outcome | L1 | 0/12 | 12/12 (16.4 s, 13.7-19.8) | 12/12 (16.4 s, 13.7-19.8) |
| single-lost-outcome | L1 | 0/12 | 12/12 (16.7 s, 13.0-22.5) | 12/12 (16.7 s, 13.0-22.5) |
| consumer-held-request | L1 | 12/12 (18.8 s, 14.4-21.2) | 12/12 (18.7 s, 14.6-20.1) | 12/12 (18.2 s, 14.4-20.1) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 38/47 (22.6 s, 3.0-52.8) | 23/47 (11.7 s, 5.5-20.8) | 38/47 (12.6 s, 3.0-36.3) |
| item-level | L1 | 24/72 (14.3 s, 6.8-21.2) | 72/72 (17.6 s, 13.0-22.5) | 72/72 (16.5 s, 6.8-22.5) |
| item-level without the malformed message | L1 | 12/60 (18.8 s, 14.4-21.2) | 60/60 (17.4 s, 13.0-22.5) | 60/60 (17.2 s, 13.0-22.5) |
| four outbox item faults | L1 | 0/48 | 48/48 (16.8 s, 13.0-22.5) | 48/48 (16.8 s, 13.0-22.5) |
| broker-unavailable | L2 | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) | 5/5 (9.0 s, 6.4-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 7/12 (13.0 s, 8.7-19.7) | 0/12 | 7/12 (13.0 s, 8.7-19.7) |
| content-media-packet-drop | L2 | 12/12 (26.1 s, 18.8-34.2) | 0/12 | 12/12 (26.1 s, 18.8-34.2) |
| held-reply | L2 | 0/12 | 12/12 (17.5 s, 14.9-20.4) | 12/12 (17.5 s, 14.9-20.4) |
| single-lost-reply | L2 | 0/12 | 12/12 (18.2 s, 13.4-21.1) | 12/12 (18.2 s, 13.4-21.1) |
| held-outcome | L2 | 0/12 | 12/12 (17.0 s, 14.6-20.5) | 12/12 (17.0 s, 14.6-20.5) |
| single-lost-outcome | L2 | 0/12 | 12/12 (18.3 s, 13.6-21.5) | 12/12 (18.3 s, 13.6-21.5) |
| consumer-held-request | L2 | 12/12 (17.8 s, 14.8-22.5) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (17.2 s, 14.4-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 36/41 (24.6 s, 6.4-35.6) | 17/41 (11.8 s, 6.4-19.8) | 36/41 (15.4 s, 6.4-34.2) |
| item-level | L2 | 24/72 (12.5 s, 5.7-22.5) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (17.0 s, 5.7-21.5) |
| item-level without the malformed message | L2 | 12/60 (17.8 s, 14.8-22.5) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (17.3 s, 13.4-21.5) |
| four outbox item faults | L2 | 0/48 | 48/48 (17.5 s, 13.4-21.5) | 48/48 (17.5 s, 13.4-21.5) |
| broker-unavailable | both loads | 16/16 (6.9 s, 3.0-10.6) | 16/16 (10.4 s, 5.5-13.0) | 16/16 (6.9 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 10/24 (12.6 s, 8.7-19.7) | 0/24 | 10/24 (12.6 s, 8.7-19.7) |
| content-media-packet-drop | both loads | 24/24 (26.1 s, 18.8-36.3) | 0/24 | 24/24 (26.1 s, 18.8-36.3) |
| held-reply | both loads | 0/24 | 24/24 (17.8 s, 14.0-22.0) | 24/24 (17.8 s, 14.0-22.0) |
| single-lost-reply | both loads | 0/24 | 24/24 (17.0 s, 13.4-21.1) | 24/24 (17.0 s, 13.4-21.1) |
| held-outcome | both loads | 0/24 | 24/24 (16.9 s, 13.7-20.5) | 24/24 (16.9 s, 13.7-20.5) |
| single-lost-outcome | both loads | 0/24 | 24/24 (17.3 s, 13.0-22.5) | 24/24 (17.3 s, 13.0-22.5) |
| consumer-held-request | both loads | 24/24 (18.7 s, 14.4-22.5) | 24/24 (17.6 s, 14.4-22.2) | 24/24 (17.4 s, 14.4-20.1) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 74/88 (24.2 s, 3.0-52.8) | 40/88 (11.8 s, 5.5-20.8) | 74/88 (13.9 s, 3.0-36.3) |
| item-level | both loads | 48/144 (14.3 s, 5.7-22.5) | 144/144 (17.5 s, 13.0-22.5) | 144/144 (16.7 s, 5.7-22.5) |
| item-level without the malformed message | both loads | 24/120 (18.7 s, 14.4-22.5) | 120/120 (17.4 s, 13.0-22.5) | 120/120 (17.3 s, 13.0-22.5) |
| four outbox item faults | both loads | 0/96 | 96/96 (17.1 s, 13.0-22.5) | 96/96 (17.1 s, 13.0-22.5) |

False alarms, all loads, all fault-free time:
  conventional               k=4 in 21.30 h: 0.19/h [0.05, 0.48] (two-sided, exact), runs with an alarm 4 of 280
  reliability alone          k=0 in 21.30 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 280
  extension                  k=4 in 21.30 h: 0.19/h [0.05, 0.48] (two-sided, exact), runs with an alarm 4 of 280
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: forest, two-largest (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension | extension without counts |
|---|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (10.4 s) | 11.0/11 [11-11] (7.2 s) | 11.0/11 [11-11] (9.7 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.8 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (21.3 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [1-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [9-12] (5.3 s) | 11.0/12 [9-12] (5.3 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.5 s) | 12.0/12 [11-12] (11.5 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.3 s) | 12.0/12 [11-12] (12.3 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [11-12] (11.2 s) | 11.0/12 [11-12] (11.2 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.9 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [6-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) | 10.0/12 [6-12] (16.8 s) |
| component-level | L1 | 45.0/47 [44-46] (10.6 s) | 24.0/47 [24-24] (11.8 s) | 45.0/47 [43-46] (10.4 s) | 45.0/47 [43-46] (10.5 s) |
| item-level | L1 | 54.5/72 [36-60] (13.3 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) | 66.0/72 [63-69] (12.3 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 60.0/60 [60-60] (14.1 s) | 57.0/60 [55-58] (12.0 s) | 57.0/60 [55-58] (12.0 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.0 s) | 47.0/48 [45-48] (12.0 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (10.6 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (21.3 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 1.0/12 [0-3] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 12.0/12 [12-12] (14.7 s) | 12.0/12 [12-12] (14.4 s) | 12.0/12 [12-12] (14.4 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.4 s) | 12.0/12 [12-12] (12.4 s) |
| malformed-message | L2 | 5.0/12 [1-10] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) | 5.0/12 [1-10] (17.7 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) | 41.0/41 [41-41] (11.8 s) |
| item-level | L2 | 29.0/72 [24-38] (16.2 s) | 72.0/72 [72-72] (14.3 s) | 72.0/72 [72-72] (14.0 s) | 65.0/72 [61-70] (13.4 s) |
| item-level without the malformed message | L2 | 23.5/60 [17-31] (15.4 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 17.0/48 [11-23] (16.5 s) | 48.0/48 [48-48] (13.6 s) | 48.0/48 [48-48] (13.4 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (11.5 s) | 16.0/16 [16-16] (9.7 s) | 16.0/16 [16-16] (8.1 s) | 16.0/16 [16-16] (10.5 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (20.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 1.0/24 [1-1] (56.3 s) | 23.0/24 [23-23] (10.6 s) | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [21-24] (6.2 s) | 23.0/24 [21-24] (6.2 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.5 s) | 24.0/24 [23-24] (12.5 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.8 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [23-24] (12.6 s) | 23.0/24 [23-24] (12.6 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 24.0/24 [24-24] (15.6 s) | 24.0/24 [24-24] (14.4 s) | 24.0/24 [24-24] (14.4 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 15.0/24 [9-20] (16.8 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) | 15.0/24 [9-20] (16.8 s) |
| component-level | both loads | 86.0/88 [85-87] (11.5 s) | 41.0/88 [41-41] (11.8 s) | 86.0/88 [84-87] (10.6 s) | 86.0/88 [84-87] (11.3 s) |
| item-level | both loads | 83.0/144 [65-94] (15.0 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) | 131.5/144 [126-137] (13.0 s) |
| item-level without the malformed message | both loads | 68.5/120 [49-80] (13.4 s) | 120.0/120 [120-120] (13.8 s) | 117.0/120 [115-118] (12.8 s) | 117.0/120 [115-118] (12.8 s) |
| four outbox item faults | both loads | 51.5/96 [33-62] (15.0 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 3.0, 1 to 6, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 12.5, 9 to 16, 20 of 20 configurations with an alarm
  extension without counts   k per configuration: median 12.5, 9 to 16, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension | extension without counts |
|---|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (9.3 s) | 11.0/11 [11-11] (10.5 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.8 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [11-12] (35.8 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.1 s) | 11.0/12 [10-12] (5.1 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (20.7 s) | 12.0/12 [11-12] (15.8 s) | 12.0/12 [11-12] (16.1 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 7.0/12 [5-11] (46.8 s) | 12.0/12 [9-12] (13.6 s) | 12.0/12 [9-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [11-12] (15.5 s) | 10.0/12 [7-11] (12.5 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 0.0/12 [0-0] | 10.0/12 [3-11] (17.5 s) | 10.0/12 [3-11] (17.5 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-3] (42.7 s) | 10.0/12 [9-10] (11.3 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [6-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) | 10.0/12 [6-12] (16.8 s) |
| component-level | L1 | 45.0/47 [44-46] (10.6 s) | 23.0/47 [23-23] (11.7 s) | 45.0/47 [44-46] (10.4 s) | 45.0/47 [44-46] (10.6 s) |
| item-level | L1 | 54.5/72 [36-60] (13.3 s) | 44.5/72 [42-50] (21.2 s) | 66.0/72 [56-68] (15.0 s) | 61.0/72 [51-65] (13.9 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 32.5/60 [30-38] (22.7 s) | 54.0/60 [44-56] (13.8 s) | 52.5/60 [40-55] (13.7 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 31.0/48 [29-35] (22.7 s) | 44.0/48 [35-46] (15.1 s) | 43.0/48 [31-45] (15.1 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (11.4 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (31.6 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (20.7 s) | 12.0/12 [12-12] (20.1 s) | 12.0/12 [12-12] (20.1 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [11-12] (43.2 s) | 12.0/12 [11-12] (18.3 s) | 12.0/12 [11-12] (18.3 s) |
| held-outcome | L2 | 1.0/12 [0-3] (42.6 s) | 12.0/12 [12-12] (22.0 s) | 12.0/12 [12-12] (22.0 s) | 12.0/12 [11-12] (27.5 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 0.0/12 [0-0] | 7.0/12 [4-9] (19.0 s) | 7.0/12 [4-9] (19.0 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 8.0/12 [6-9] (38.6 s) | 11.0/12 [9-12] (16.6 s) | 11.0/12 [9-12] (16.6 s) |
| malformed-message | L2 | 5.0/12 [1-10] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) | 5.0/12 [1-10] (17.7 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) | 41.0/41 [41-41] (12.1 s) |
| item-level | L2 | 29.0/72 [24-38] (16.2 s) | 56.0/72 [53-57] (22.0 s) | 66.0/72 [62-68] (19.0 s) | 58.0/72 [56-65] (19.3 s) |
| item-level without the malformed message | L2 | 23.5/60 [17-31] (15.4 s) | 44.0/60 [41-45] (24.5 s) | 54.0/60 [50-56] (19.2 s) | 53.5/60 [50-56] (19.7 s) |
| four outbox item faults | L2 | 17.0/48 [11-23] (16.5 s) | 36.0/48 [35-36] (22.5 s) | 43.0/48 [39-45] (19.8 s) | 43.0/48 [39-45] (20.4 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (11.5 s) | 16.0/16 [16-16] (10.4 s) | 16.0/16 [16-16] (9.1 s) | 16.0/16 [16-16] (10.7 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [23-24] (31.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.6 s) | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (6.0 s) | 23.0/24 [22-24] (6.0 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (20.8 s) | 24.0/24 [23-24] (18.0 s) | 24.0/24 [23-24] (18.3 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 19.0/24 [16-23] (45.5 s) | 24.0/24 [21-24] (15.1 s) | 24.0/24 [21-24] (15.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.8 s) | 24.0/24 [24-24] (21.7 s) | 23.0/24 [23-24] (20.0 s) | 22.0/24 [19-23] (22.0 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 0.0/24 [0-0] | 17.0/24 [7-19] (18.0 s) | 17.0/24 [7-19] (18.0 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 9.0/24 [7-11] (39.6 s) | 21.0/24 [18-22] (12.7 s) | 21.0/24 [18-22] (12.7 s) |
| malformed-message | both loads | 15.0/24 [9-20] (16.8 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) | 15.0/24 [9-20] (16.8 s) |
| component-level | both loads | 86.0/88 [85-87] (11.5 s) | 40.0/88 [40-40] (11.8 s) | 86.0/88 [85-87] (10.6 s) | 86.0/88 [85-87] (11.4 s) |
| item-level | both loads | 83.0/144 [65-94] (15.0 s) | 100.0/144 [95-106] (21.9 s) | 132.0/144 [120-135] (17.0 s) | 120.0/144 [108-128] (16.9 s) |
| item-level without the malformed message | both loads | 68.5/120 [49-80] (13.4 s) | 76.0/120 [71-82] (23.2 s) | 108.0/120 [96-111] (16.9 s) | 106.0/120 [92-110] (17.0 s) |
| four outbox item faults | both loads | 51.5/96 [33-62] (15.0 s) | 67.0/96 [64-71] (22.7 s) | 87.0/96 [77-90] (17.8 s) | 85.5/96 [73-89] (17.7 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 0.0, 0 to 1, 8 of 20 configurations with an alarm
  extension                  k per configuration: median 9.5, 7 to 14, 20 of 20 configurations with an alarm
  extension without counts   k per configuration: median 9.5, 7 to 14, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, two-largest, not scored (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (17.2 s) | 11.0/11 [11-11] (10.4 s) | 11.0/11 [11-11] (7.2 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (33.2 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [0-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [9-12] (5.3 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.5 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.5 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [11-12] (11.2 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.7 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [7-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 45.0/47 [44-46] (11.6 s) | 24.0/47 [23-24] (11.8 s) | 45.0/47 [43-46] (10.4 s) |
| item-level | L1 | 56.0/72 [35-62] (13.3 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 60.0/60 [60-60] (14.1 s) | 57.0/60 [55-58] (12.0 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.0 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 1.0/12 [0-3] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 12.0/12 [12-12] (14.5 s) | 12.0/12 [12-12] (14.4 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 12.0/12 [12-12] (12.8 s) | 12.0/12 [12-12] (12.6 s) |
| malformed-message | L2 | 6.0/12 [3-11] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) |
| item-level | L2 | 30.0/72 [25-37] (16.6 s) | 72.0/72 [72-72] (14.3 s) | 72.0/72 [72-72] (14.0 s) |
| item-level without the malformed message | L2 | 23.5/60 [17-31] (15.4 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 17.0/48 [11-23] (16.5 s) | 48.0/48 [48-48] (13.5 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (17.5 s) | 16.0/16 [16-16] (9.7 s) | 16.0/16 [16-16] (8.1 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 1.0/24 [0-1] (56.3 s) | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [21-24] (6.2 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.5 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.6 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [23-24] (12.6 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 24.0/24 [24-24] (15.9 s) | 24.0/24 [24-24] (14.8 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 16.0/24 [13-21] (17.3 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 86.0/88 [85-87] (13.7 s) | 41.0/88 [40-41] (11.8 s) | 86.0/88 [84-87] (10.6 s) |
| item-level | both loads | 84.5/144 [65-96] (15.0 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) |
| item-level without the malformed message | both loads | 68.0/120 [49-80] (13.4 s) | 120.0/120 [120-120] (13.8 s) | 117.0/120 [115-118] (12.8 s) |
| four outbox item faults | both loads | 51.5/96 [33-62] (14.9 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 2.5, 0 to 6, 19 of 20 configurations with an alarm
  extension                  k per configuration: median 12.0, 10 to 16, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain, not scored (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (17.2 s) | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (9.3 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (33.2 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.1 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (20.5 s) | 12.0/12 [11-12] (15.8 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 8.5/12 [4-12] (46.8 s) | 12.0/12 [10-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [11-12] (15.5 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 0.0/12 [0-0] | 10.0/12 [3-11] (17.5 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-4] (42.7 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [7-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 45.0/47 [44-46] (11.6 s) | 23.0/47 [23-23] (11.7 s) | 45.0/47 [44-46] (10.4 s) |
| item-level | L1 | 56.0/72 [35-62] (13.3 s) | 46.0/72 [41-52] (21.2 s) | 66.0/72 [57-68] (15.0 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 34.0/60 [29-40] (22.8 s) | 54.0/60 [45-56] (13.8 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 32.5/48 [28-36] (22.7 s) | 44.0/48 [36-46] (15.1 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (20.5 s) | 12.0/12 [12-12] (19.4 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [11-12] (41.6 s) | 12.0/12 [11-12] (20.2 s) |
| held-outcome | L2 | 1.0/12 [0-3] (42.6 s) | 12.0/12 [12-12] (22.0 s) | 12.0/12 [12-12] (22.0 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 0.0/12 [0-0] | 7.0/12 [4-9] (19.0 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 8.0/12 [5-12] (39.4 s) | 10.0/12 [9-12] (16.9 s) |
| malformed-message | L2 | 6.0/12 [3-11] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) |
| item-level | L2 | 30.0/72 [25-37] (16.6 s) | 55.0/72 [52-60] (22.0 s) | 66.0/72 [61-69] (19.1 s) |
| item-level without the malformed message | L2 | 23.5/60 [17-31] (15.4 s) | 43.0/60 [40-48] (24.4 s) | 54.0/60 [49-57] (19.5 s) |
| four outbox item faults | L2 | 17.0/48 [11-23] (16.5 s) | 36.0/48 [35-36] (22.4 s) | 43.0/48 [39-45] (20.2 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (17.5 s) | 16.0/16 [16-16] (10.4 s) | 16.0/16 [16-16] (9.1 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (6.0 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (20.4 s) | 24.0/24 [23-24] (18.0 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 20.5/24 [16-24] (44.4 s) | 24.0/24 [22-24] (15.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.6 s) | 24.0/24 [24-24] (21.7 s) | 23.0/24 [23-24] (20.0 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 0.0/24 [0-0] | 17.0/24 [7-19] (18.0 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 9.0/24 [6-13] (39.8 s) | 20.0/24 [18-22] (13.2 s) |
| malformed-message | both loads | 16.0/24 [13-21] (17.3 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 86.0/88 [85-87] (13.7 s) | 40.0/88 [40-40] (11.8 s) | 86.0/88 [85-87] (10.6 s) |
| item-level | both loads | 84.5/144 [65-96] (15.0 s) | 101.5/144 [95-108] (21.9 s) | 131.5/144 [121-135] (17.0 s) |
| item-level without the malformed message | both loads | 68.0/120 [49-80] (13.4 s) | 77.5/120 [71-84] (23.1 s) | 107.5/120 [97-111] (16.9 s) |
| four outbox item faults | both loads | 51.5/96 [33-62] (14.9 s) | 68.5/96 [64-72] (22.6 s) | 87.0/96 [78-90] (18.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 0.5, 0 to 1, 10 of 20 configurations with an alarm
  extension                  k per configuration: median 9.5, 8 to 14, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Detection: single forest, two-largest (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 0.0/11 [0-1] (42.5 s) | 11.0/11 [11-11] (10.4 s) | 8.0/11 [6-10] (30.2 s) |
| content-db-lock | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.6 s) | 1.0/12 [0-4] (40.8 s) |
| media-pod-replacement | L1 | 0.0/12 [0-0] | 1.0/12 [0-1] (56.3 s) | 0.0/12 [0-0] |
| content-media-packet-drop | L1 | 0.0/12 [0-1] (28.9 s) | 0.0/12 [0-0] | 0.0/12 [0-0] |
| held-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.7 s) | 0.0/12 [0-0] |
| single-lost-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.6 s) | 0.0/12 [0-0] |
| held-outcome | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (14.5 s) | 0.0/12 [0-0] |
| single-lost-outcome | L1 | 0.5/12 [0-1] (23.0 s) | 12.0/12 [12-12] (16.6 s) | 0.5/12 [0-1] (23.0 s) |
| consumer-held-request | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (14.0 s) | 0.0/12 [0-0] |
| malformed-message | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (18.6 s) | 0.0/12 [0-0] |
| component-level | L1 | 0.0/47 [0-2] (42.5 s) | 24.0/47 [23-24] (11.8 s) | 8.5/47 [7-14] (30.5 s) |
| item-level | L1 | 0.5/72 [0-1] (23.0 s) | 72.0/72 [72-72] (14.9 s) | 0.5/72 [0-1] (23.0 s) |
| item-level without the malformed message | L1 | 0.5/60 [0-1] (23.0 s) | 60.0/60 [60-60] (14.2 s) | 0.5/60 [0-1] (23.0 s) |
| four outbox item faults | L1 | 0.5/48 [0-1] (23.0 s) | 48.0/48 [48-48] (14.0 s) | 0.5/48 [0-1] (23.0 s) |
| broker-unavailable | L2 | 2.0/5 [1-4] (34.0 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (26.4 s) |
| content-db-lock | L2 | 7.0/12 [2-11] (37.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [9-12] (33.6 s) |
| media-pod-replacement | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L2 | 4.5/12 [0-9] (36.6 s) | 0.0/12 [0-0] | 3.0/12 [0-9] (36.4 s) |
| held-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.2 s) | 0.0/12 [0-0] |
| single-lost-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.9 s) | 0.0/12 [0-0] |
| held-outcome | L2 | 0.0/12 [0-1] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 1.0/12 [1-1] (42.6 s) |
| single-lost-outcome | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (15.2 s) | 0.0/12 [0-1] (53.6 s) |
| consumer-held-request | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.8 s) | 0.0/12 [0-0] |
| malformed-message | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (17.5 s) | 0.0/12 [0-0] |
| component-level | L2 | 13.5/41 [4-24] (36.6 s) | 17.0/41 [17-17] (12.8 s) | 19.0/41 [14-26] (31.6 s) |
| item-level | L2 | 0.0/72 [0-1] (42.6 s) | 72.0/72 [72-72] (14.3 s) | 1.0/72 [1-2] (42.6 s) |
| item-level without the malformed message | L2 | 0.0/60 [0-1] (42.6 s) | 60.0/60 [60-60] (13.4 s) | 1.0/60 [1-2] (42.6 s) |
| four outbox item faults | L2 | 0.0/48 [0-1] (42.6 s) | 48.0/48 [48-48] (13.6 s) | 1.0/48 [1-2] (42.6 s) |
| broker-unavailable | both loads | 2.0/16 [1-5] (35.0 s) | 16.0/16 [16-16] (9.7 s) | 13.0/16 [11-15] (28.2 s) |
| content-db-lock | both loads | 7.0/24 [2-11] (37.8 s) | 24.0/24 [24-24] (12.8 s) | 12.5/24 [9-16] (34.8 s) |
| media-pod-replacement | both loads | 0.0/24 [0-0] | 1.0/24 [0-1] (56.3 s) | 0.0/24 [0-0] |
| content-media-packet-drop | both loads | 4.5/24 [0-10] (36.4 s) | 0.0/24 [0-0] | 3.0/24 [0-9] (36.4 s) |
| held-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (13.0 s) | 0.0/24 [0-0] |
| single-lost-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (13.6 s) | 0.0/24 [0-0] |
| held-outcome | both loads | 0.0/24 [0-1] (42.6 s) | 24.0/24 [24-24] (14.2 s) | 1.0/24 [1-1] (42.6 s) |
| single-lost-outcome | both loads | 0.5/24 [0-1] (23.0 s) | 24.0/24 [24-24] (16.2 s) | 1.0/24 [0-1] (23.0 s) |
| consumer-held-request | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (13.9 s) | 0.0/24 [0-0] |
| malformed-message | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (18.1 s) | 0.0/24 [0-0] |
| component-level | both loads | 14.0/88 [4-26] (36.6 s) | 41.0/88 [40-41] (11.9 s) | 28.0/88 [21-40] (31.1 s) |
| item-level | both loads | 1.0/144 [0-1] (23.0 s) | 144.0/144 [144-144] (14.7 s) | 2.0/144 [1-2] (32.8 s) |
| item-level without the malformed message | both loads | 1.0/120 [0-1] (23.0 s) | 120.0/120 [120-120] (13.8 s) | 2.0/120 [1-2] (32.8 s) |
| four outbox item faults | both loads | 1.0/96 [0-1] (23.0 s) | 96.0/96 [96-96] (13.8 s) | 2.0/96 [1-2] (32.8 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 6.0, 5 to 9, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 2.5, 1 to 5, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 6.0, 5 to 9, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 12.5 of 24, reliability alone 0.0 of 24, extension 12.5 of 24, conventional against reliability alone: 0.0009765625

== Detection: single forest, plain (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 0.0/11 [0-1] (42.5 s) | 11.0/11 [11-11] (14.6 s) | 11.0/11 [7-11] (26.7 s) |
| content-db-lock | L1 | 0.0/12 [0-0] | 12.0/12 [11-12] (30.6 s) | 1.0/12 [0-4] (40.7 s) |
| media-pod-replacement | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L1 | 0.0/12 [0-1] (28.9 s) | 0.0/12 [0-0] | 0.0/12 [0-0] |
| held-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (21.6 s) | 0.0/12 [0-0] |
| single-lost-reply | L1 | 0.0/12 [0-0] | 6.0/12 [3-10] (46.8 s) | 0.0/12 [0-0] |
| held-outcome | L1 | 0.0/12 [0-0] | 11.0/12 [9-11] (22.6 s) | 0.5/12 [0-1] (25.0 s) |
| single-lost-outcome | L1 | 0.5/12 [0-1] (23.0 s) | 0.0/12 [0-0] | 0.0/12 [0-1] (23.0 s) |
| consumer-held-request | L1 | 0.0/12 [0-0] | 1.0/12 [1-3] (42.7 s) | 0.0/12 [0-0] |
| malformed-message | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| component-level | L1 | 0.0/47 [0-2] (42.5 s) | 23.0/47 [22-23] (22.9 s) | 12.0/47 [7-15] (26.9 s) |
| item-level | L1 | 0.5/72 [0-1] (23.0 s) | 31.0/72 [27-34] (23.3 s) | 1.0/72 [0-2] (24.0 s) |
| item-level without the malformed message | L1 | 0.5/60 [0-1] (23.0 s) | 31.0/60 [27-34] (23.3 s) | 1.0/60 [0-2] (24.0 s) |
| four outbox item faults | L1 | 0.5/48 [0-1] (23.0 s) | 29.0/48 [26-33] (23.2 s) | 1.0/48 [0-2] (24.0 s) |
| broker-unavailable | L2 | 2.0/5 [1-4] (34.0 s) | 5.0/5 [5-5] (11.4 s) | 5.0/5 [5-5] (21.4 s) |
| content-db-lock | L2 | 7.0/12 [2-11] (37.8 s) | 12.0/12 [12-12] (26.3 s) | 11.5/12 [10-12] (32.8 s) |
| media-pod-replacement | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L2 | 4.5/12 [0-9] (36.6 s) | 0.0/12 [0-0] | 3.0/12 [0-6] (35.3 s) |
| held-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (21.8 s) | 0.0/12 [0-1] (22.9 s) |
| single-lost-reply | L2 | 0.0/12 [0-0] | 11.0/12 [7-12] (45.2 s) | 0.0/12 [0-0] |
| held-outcome | L2 | 0.0/12 [0-1] (42.6 s) | 12.0/12 [12-12] (22.0 s) | 1.0/12 [1-1] (37.6 s) |
| single-lost-outcome | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| consumer-held-request | L2 | 0.0/12 [0-0] | 6.5/12 [4-8] (39.8 s) | 0.0/12 [0-0] |
| malformed-message | L2 | 0.0/12 [0-0] | 1.0/12 [0-2] (16.1 s) | 0.0/12 [0-0] |
| component-level | L2 | 13.5/41 [4-24] (36.6 s) | 17.0/41 [17-17] (23.2 s) | 20.0/41 [16-22] (31.1 s) |
| item-level | L2 | 0.0/72 [0-1] (42.6 s) | 43.0/72 [37-45] (24.6 s) | 1.0/72 [1-2] (37.6 s) |
| item-level without the malformed message | L2 | 0.0/60 [0-1] (42.6 s) | 42.0/60 [36-44] (24.8 s) | 1.0/60 [1-2] (37.6 s) |
| four outbox item faults | L2 | 0.0/48 [0-1] (42.6 s) | 35.0/48 [31-36] (23.0 s) | 1.0/48 [1-2] (37.6 s) |
| broker-unavailable | both loads | 2.0/16 [1-5] (35.0 s) | 16.0/16 [16-16] (13.1 s) | 16.0/16 [12-16] (24.3 s) |
| content-db-lock | both loads | 7.0/24 [2-11] (37.8 s) | 24.0/24 [23-24] (28.3 s) | 12.0/24 [10-16] (33.8 s) |
| media-pod-replacement | both loads | 0.0/24 [0-0] | 0.0/24 [0-0] | 0.0/24 [0-0] |
| content-media-packet-drop | both loads | 4.5/24 [0-10] (36.4 s) | 0.0/24 [0-0] | 3.0/24 [0-6] (35.3 s) |
| held-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (21.7 s) | 0.0/24 [0-1] (22.9 s) |
| single-lost-reply | both loads | 0.0/24 [0-0] | 17.5/24 [11-22] (45.6 s) | 0.0/24 [0-0] |
| held-outcome | both loads | 0.0/24 [0-1] (42.6 s) | 23.0/24 [21-23] (22.1 s) | 1.5/24 [1-2] (32.6 s) |
| single-lost-outcome | both loads | 0.5/24 [0-1] (23.0 s) | 0.0/24 [0-0] | 0.0/24 [0-1] (23.0 s) |
| consumer-held-request | both loads | 0.0/24 [0-0] | 8.0/24 [6-11] (40.4 s) | 0.0/24 [0-0] |
| malformed-message | both loads | 0.0/24 [0-0] | 1.0/24 [0-2] (16.1 s) | 0.0/24 [0-0] |
| component-level | both loads | 14.0/88 [4-26] (36.6 s) | 40.0/88 [39-40] (23.0 s) | 31.5/88 [23-36] (30.4 s) |
| item-level | both loads | 1.0/144 [0-1] (23.0 s) | 73.0/144 [65-78] (23.8 s) | 2.0/144 [1-4] (28.3 s) |
| item-level without the malformed message | both loads | 1.0/120 [0-1] (23.0 s) | 72.5/120 [64-78] (24.0 s) | 2.0/120 [1-4] (28.3 s) |
| four outbox item faults | both loads | 1.0/96 [0-1] (23.0 s) | 64.0/96 [58-69] (23.2 s) | 2.0/96 [1-4] (28.3 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 6.0, 5 to 9, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 1.0, 0 to 1, 17 of 20 configurations with an alarm
  extension                  k per configuration: median 5.5, 5 to 7, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 12.5 of 24, reliability alone 0.0 of 24, extension 12.5 of 24, conventional against reliability alone: 0.0009765625

== Detection: forest, two-largest, own two rows (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (10.4 s) | 11.0/11 [11-11] (7.2 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.8 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [1-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [9-12] (5.3 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.5 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.3 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [11-12] (11.2 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.9 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [6-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 45.0/47 [44-46] (10.6 s) | 24.0/47 [24-24] (11.8 s) | 45.0/47 [43-46] (10.4 s) |
| item-level | L1 | 54.5/72 [36-60] (13.3 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 60.0/60 [60-60] (14.1 s) | 57.0/60 [55-58] (12.0 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.0 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 0.5/12 [0-3] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 12.0/12 [12-12] (14.7 s) | 12.0/12 [12-12] (14.4 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.4 s) |
| malformed-message | L2 | 5.0/12 [1-10] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) |
| item-level | L2 | 29.0/72 [24-38] (16.2 s) | 72.0/72 [72-72] (14.3 s) | 72.0/72 [72-72] (14.0 s) |
| item-level without the malformed message | L2 | 23.0/60 [17-31] (15.2 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 16.5/48 [11-23] (16.5 s) | 48.0/48 [48-48] (13.6 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (11.5 s) | 16.0/16 [16-16] (9.7 s) | 16.0/16 [16-16] (8.1 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 1.0/24 [1-1] (56.3 s) | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [21-24] (6.2 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.5 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.2 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [23-24] (12.6 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 24.0/24 [24-24] (15.6 s) | 24.0/24 [24-24] (14.4 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 15.0/24 [9-20] (16.8 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 86.0/88 [85-87] (11.5 s) | 41.0/88 [41-41] (11.8 s) | 86.0/88 [84-87] (10.6 s) |
| item-level | both loads | 82.0/144 [65-94] (14.8 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) |
| item-level without the malformed message | both loads | 68.0/120 [49-80] (13.4 s) | 120.0/120 [120-120] (13.8 s) | 117.0/120 [115-118] (12.8 s) |
| four outbox item faults | both loads | 51.0/96 [33-62] (14.9 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 3.0, 1 to 6, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 12.5, 9 to 16, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain, own two rows (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (10.5 s) | 11.0/11 [11-11] (9.3 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.8 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [10-12] (5.1 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.1 s) |
| held-reply | L1 | 7.0/12 [3-8] (9.0 s) | 12.0/12 [12-12] (20.7 s) | 12.0/12 [11-12] (15.8 s) |
| single-lost-reply | L1 | 12.0/12 [8-12] (13.6 s) | 7.0/12 [5-11] (46.8 s) | 12.0/12 [9-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.7 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [11-12] (15.5 s) |
| single-lost-outcome | L1 | 10.0/12 [3-11] (17.5 s) | 0.0/12 [0-0] | 10.0/12 [3-11] (17.5 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-3] (42.7 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 10.0/12 [6-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 45.0/47 [44-46] (10.6 s) | 23.0/47 [23-23] (11.7 s) | 45.0/47 [44-46] (10.4 s) |
| item-level | L1 | 54.5/72 [36-60] (13.3 s) | 44.5/72 [42-50] (21.2 s) | 66.0/72 [56-68] (15.0 s) |
| item-level without the malformed message | L1 | 47.0/60 [25-50] (12.7 s) | 32.5/60 [30-38] (22.7 s) | 54.0/60 [44-56] (13.8 s) |
| four outbox item faults | L1 | 37.0/48 [16-40] (13.4 s) | 31.0/48 [29-35] (22.7 s) | 44.0/48 [35-46] (15.2 s) |
| broker-unavailable | L2 | 5.0/5 [5-5] (17.1 s) | 5.0/5 [5-5] (9.0 s) | 5.0/5 [5-5] (9.0 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [1-3] (12.5 s) | 12.0/12 [12-12] (20.7 s) | 12.0/12 [12-12] (20.1 s) |
| single-lost-reply | L2 | 7.0/12 [4-10] (13.9 s) | 12.0/12 [11-12] (43.2 s) | 12.0/12 [11-12] (21.2 s) |
| held-outcome | L2 | 0.5/12 [0-3] (42.6 s) | 12.0/12 [12-12] (22.0 s) | 12.0/12 [12-12] (22.0 s) |
| single-lost-outcome | L2 | 7.0/12 [4-9] (19.0 s) | 0.0/12 [0-0] | 7.0/12 [4-9] (19.0 s) |
| consumer-held-request | L2 | 7.0/12 [6-8] (12.5 s) | 8.0/12 [6-9] (38.6 s) | 11.0/12 [9-12] (16.6 s) |
| malformed-message | L2 | 5.0/12 [1-10] (17.7 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 41.0/41 [41-41] (13.7 s) | 17.0/41 [17-17] (11.8 s) | 41.0/41 [41-41] (10.8 s) |
| item-level | L2 | 29.0/72 [24-38] (16.2 s) | 56.0/72 [53-57] (22.0 s) | 66.0/72 [62-68] (19.1 s) |
| item-level without the malformed message | L2 | 23.0/60 [17-31] (15.2 s) | 44.0/60 [41-45] (24.5 s) | 54.0/60 [50-56] (19.4 s) |
| four outbox item faults | L2 | 16.5/48 [11-23] (16.5 s) | 36.0/48 [35-36] (22.5 s) | 43.0/48 [39-45] (20.2 s) |
| broker-unavailable | both loads | 16.0/16 [16-16] (11.5 s) | 16.0/16 [16-16] (10.4 s) | 16.0/16 [16-16] (9.1 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (31.9 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.6 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.6 s) |
| content-media-packet-drop | both loads | 23.0/24 [22-24] (6.0 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (6.0 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.9 s) | 24.0/24 [24-24] (20.8 s) | 24.0/24 [23-24] (18.0 s) |
| single-lost-reply | both loads | 18.0/24 [16-22] (13.5 s) | 19.0/24 [16-23] (45.5 s) | 24.0/24 [21-24] (15.1 s) |
| held-outcome | both loads | 8.5/24 [3-12] (10.2 s) | 24.0/24 [24-24] (21.7 s) | 23.0/24 [23-24] (20.2 s) |
| single-lost-outcome | both loads | 17.0/24 [7-19] (18.0 s) | 0.0/24 [0-0] | 17.0/24 [7-19] (18.0 s) |
| consumer-held-request | both loads | 16.0/24 [16-18] (12.5 s) | 9.0/24 [7-11] (39.6 s) | 21.0/24 [18-22] (12.7 s) |
| malformed-message | both loads | 15.0/24 [9-20] (16.8 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 86.0/88 [85-87] (11.5 s) | 40.0/88 [40-40] (11.8 s) | 86.0/88 [85-87] (10.6 s) |
| item-level | both loads | 82.0/144 [65-94] (14.8 s) | 100.0/144 [95-106] (21.9 s) | 132.0/144 [120-135] (17.0 s) |
| item-level without the malformed message | both loads | 68.0/120 [49-80] (13.4 s) | 76.0/120 [71-82] (23.2 s) | 108.0/120 [96-111] (16.9 s) |
| four outbox item faults | both loads | 51.0/96 [33-62] (14.9 s) | 67.0/96 [64-71] (22.7 s) | 87.0/96 [77-90] (17.8 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 7 to 14, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 0.0, 0 to 1, 8 of 20 configurations with an alarm
  extension                  k per configuration: median 9.5, 7 to 14, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.00048828125

== Chance reference: thresholds ==
  component-level: added from t0 only 0, before the onset only 0, p = no test
  item-level: added from t0 only 96, before the onset only 0, p = 2.524354896707238e-29
  item-level without the malformed message: added from t0 only 96, before the onset only 0, p = 2.524354896707238e-29
== Chance reference: thresholds, flow balance variant ==
  component-level: added from t0 only 0, before the onset only 0, p = no test
  item-level: added from t0 only 96, before the onset only 0, p = 2.524354896707238e-29
  item-level without the malformed message: added from t0 only 96, before the onset only 0, p = 2.524354896707238e-29
== Chance reference: forest, two-largest ==
  component-level: added from t0 only 0, before the onset only 0, p = no test
  item-level: added from t0 only 52, before the onset only 0, p = 4.440892098500626e-16
  item-level without the malformed message: added from t0 only 46, before the onset only 0, p = 2.842170943040401e-14
== Chance reference: forest, plain ==
  component-level: added from t0 only 0, before the onset only 0, p = no test
  item-level: added from t0 only 44, before the onset only 0, p = 1.1368683772161603e-13
  item-level without the malformed message: added from t0 only 38, before the onset only 0, p = 7.275957614183426e-12
Holm over the four tests: thresholds, component-level: p no test, adjusted None / thresholds, item-level: p 2.524354896707238e-29, adjusted 1.0097419586828951e-28 / forest, two-largest, component-level: p no test, adjusted None / forest, two-largest, item-level: p 4.440892098500626e-16, adjusted 1.3322676295501878e-15

Classifier conventional | 30 s                                        macro-F1 L1 0.786 (0.774-0.804), L2 0.714 (0.691-0.744)
Classifier conventional | 60 s                                        macro-F1 L1 0.780 (0.770-0.784), L2 0.714 (0.699-0.731)
Classifier conventional | 60 s | burst class                          macro-F1 L1 0.765 (0.750-0.781), L2 0.743 (0.729-0.754)
Classifier conventional | 60 s | zero fill                            macro-F1 L1 0.780 (0.770-0.784), L2 0.714 (0.699-0.731)
Classifier conventional, single target (variant) | 60 s      macro-F1 L1 0.768 (0.753-0.780), L2 0.738 (0.722-0.753)
Classifier extension | 30 s                                           macro-F1 L1 0.994 (0.985-1.000), L2 0.972 (0.963-0.979)
Classifier extension | 60 s                                           macro-F1 L1 0.994 (0.992-1.000), L2 1.000 (1.000-1.000)
Classifier extension | 60 s | burst class                             macro-F1 L1 0.993 (0.988-0.996), L2 0.992 (0.992-0.992)
Classifier extension | 60 s | zero fill                               macro-F1 L1 0.994 (0.992-1.000), L2 1.000 (1.000-1.000)
Classifier reliability alone | 30 s                                   macro-F1 L1 0.796 (0.781-0.809), L2 0.828 (0.819-0.834)
Classifier reliability alone | 60 s                                   macro-F1 L1 0.886 (0.880-0.894), L2 0.941 (0.931-0.947)
Classifier reliability alone | 60 s | burst class                     macro-F1 L1 0.886 (0.878-0.903), L2 0.928 (0.921-0.943)
Classifier reliability alone | 60 s | zero fill                       macro-F1 L1 0.886 (0.880-0.894), L2 0.941 (0.931-0.947)
Detect, then classify, conventional       macro-F1 over eleven: L1 0.509, L2 0.530, over the ten faults: L1 0.531, L2 0.552
Detect, then classify, reliability alone  macro-F1 over eleven: L1 0.773, L2 0.730, over the ten faults: L1 0.800, L2 0.753
Detect, then classify, extension          macro-F1 over eleven: L1 0.916, L2 0.923, over the ten faults: L1 0.935, L2 0.935
