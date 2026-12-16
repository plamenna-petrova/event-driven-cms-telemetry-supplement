Runs tested: 288 in blocks [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12]. Fault-free time: fault-free runs 11.61 h, before the onset 10.00 h, all fault-free time 21.61 h
Missing rows: none, analysis windows not ending with the load: 0, read model not verified: 8 runs

== Detection: thresholds (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12/12 (5.7 s, 3.0-9.0) | 12/12 (10.5 s, 5.5-13.0) | 12/12 (5.7 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 3/12 (10.7 s, 10.6-15.4) | 0/12 | 3/12 (10.7 s, 10.6-15.4) |
| content-media-packet-drop | L1 | 12/12 (25.9 s, 18.9-36.3) | 0/12 | 12/12 (25.9 s, 18.9-36.3) |
| held-reply | L1 | 0/12 | 12/12 (17.9 s, 14.0-22.0) | 12/12 (17.9 s, 14.0-22.0) |
| single-lost-reply | L1 | 0/12 | 12/12 (16.7 s, 13.7-20.7) | 12/12 (16.7 s, 13.7-20.7) |
| held-outcome | L1 | 0/12 | 12/12 (16.4 s, 13.7-19.8) | 12/12 (16.4 s, 13.7-19.8) |
| single-lost-outcome | L1 | 0/12 | 12/12 (16.7 s, 13.0-22.5) | 12/12 (16.7 s, 13.0-22.5) |
| consumer-held-request | L1 | 12/12 (18.8 s, 14.4-21.2) | 12/12 (18.7 s, 14.6-20.1) | 12/12 (18.2 s, 14.4-20.1) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 39/48 (21.4 s, 3.0-52.8) | 24/48 (11.3 s, 5.5-20.8) | 39/48 (12.5 s, 3.0-36.3) |
| item-level | L1 | 24/72 (14.3 s, 6.8-21.2) | 72/72 (17.6 s, 13.0-22.5) | 72/72 (16.5 s, 6.8-22.5) |
| item-level without the malformed message | L1 | 12/60 (18.8 s, 14.4-21.2) | 60/60 (17.4 s, 13.0-22.5) | 60/60 (17.2 s, 13.0-22.5) |
| four outbox item faults | L1 | 0/48 | 48/48 (16.8 s, 13.0-22.5) | 48/48 (16.8 s, 13.0-22.5) |
| broker-unavailable | L2 | 12/12 (6.7 s, 4.6-10.6) | 12/12 (9.3 s, 4.9-13.3) | 12/12 (6.7 s, 4.6-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 6/12 (12.6 s, 8.7-15.2) | 0/12 | 6/12 (12.6 s, 8.7-15.2) |
| content-media-packet-drop | L2 | 12/12 (26.1 s, 18.8-34.2) | 0/12 | 12/12 (26.1 s, 18.8-34.2) |
| held-reply | L2 | 0/12 | 12/12 (17.5 s, 14.9-20.4) | 12/12 (17.5 s, 14.9-20.4) |
| single-lost-reply | L2 | 0/12 | 12/12 (18.2 s, 13.4-21.1) | 12/12 (18.2 s, 13.4-21.1) |
| held-outcome | L2 | 0/12 | 12/12 (17.0 s, 14.6-20.5) | 12/12 (17.0 s, 14.6-20.5) |
| single-lost-outcome | L2 | 0/12 | 12/12 (18.3 s, 13.6-21.5) | 12/12 (18.3 s, 13.6-21.5) |
| consumer-held-request | L2 | 12/12 (17.8 s, 14.8-22.5) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (17.2 s, 14.4-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 42/48 (22.5 s, 4.6-35.6) | 24/48 (10.7 s, 4.9-19.8) | 42/48 (12.9 s, 4.6-34.2) |
| item-level | L2 | 24/72 (12.5 s, 5.7-22.5) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (17.0 s, 5.7-21.5) |
| item-level without the malformed message | L2 | 12/60 (17.8 s, 14.8-22.5) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (17.3 s, 13.4-21.5) |
| four outbox item faults | L2 | 0/48 | 48/48 (17.5 s, 13.4-21.5) | 48/48 (17.5 s, 13.4-21.5) |
| broker-unavailable | both loads | 24/24 (6.1 s, 3.0-10.6) | 24/24 (9.7 s, 4.9-13.3) | 24/24 (6.1 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 9/24 (12.1 s, 8.7-15.4) | 0/24 | 9/24 (12.1 s, 8.7-15.4) |
| content-media-packet-drop | both loads | 24/24 (26.1 s, 18.8-36.3) | 0/24 | 24/24 (26.1 s, 18.8-36.3) |
| held-reply | both loads | 0/24 | 24/24 (17.8 s, 14.0-22.0) | 24/24 (17.8 s, 14.0-22.0) |
| single-lost-reply | both loads | 0/24 | 24/24 (17.0 s, 13.4-21.1) | 24/24 (17.0 s, 13.4-21.1) |
| held-outcome | both loads | 0/24 | 24/24 (16.9 s, 13.7-20.5) | 24/24 (16.9 s, 13.7-20.5) |
| single-lost-outcome | both loads | 0/24 | 24/24 (17.3 s, 13.0-22.5) | 24/24 (17.3 s, 13.0-22.5) |
| consumer-held-request | both loads | 24/24 (18.7 s, 14.4-22.5) | 24/24 (17.6 s, 14.4-22.2) | 24/24 (17.4 s, 14.4-20.1) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 81/96 (22.2 s, 3.0-52.8) | 48/96 (10.8 s, 4.9-20.8) | 81/96 (12.8 s, 3.0-36.3) |
| item-level | both loads | 48/144 (14.3 s, 5.7-22.5) | 144/144 (17.5 s, 13.0-22.5) | 144/144 (16.7 s, 5.7-22.5) |
| item-level without the malformed message | both loads | 24/120 (18.7 s, 14.4-22.5) | 120/120 (17.4 s, 13.0-22.5) | 120/120 (17.3 s, 13.0-22.5) |
| four outbox item faults | both loads | 0/96 | 96/96 (17.1 s, 13.0-22.5) | 96/96 (17.1 s, 13.0-22.5) |

False alarms, all loads, all fault-free time:
  conventional               k=4 in 21.61 h: 0.19/h [0.05, 0.47] (two-sided, exact), runs with an alarm 4 of 288
  reliability alone          k=0 in 21.61 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 288
  extension                  k=4 in 21.61 h: 0.19/h [0.05, 0.47] (two-sided, exact), runs with an alarm 4 of 288
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: thresholds, node CPU limit variant (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12/12 (5.7 s, 3.0-9.0) | 12/12 (10.5 s, 5.5-13.0) | 12/12 (5.7 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 10/12 (7.5 s, 0.7-11.7) | 0/12 | 10/12 (7.5 s, 0.7-11.7) |
| content-media-packet-drop | L1 | 12/12 (9.4 s, 1.9-15.9) | 0/12 | 12/12 (9.4 s, 1.9-15.9) |
| held-reply | L1 | 11/12 (9.9 s, 1.4-18.1) | 12/12 (17.9 s, 14.0-22.0) | 12/12 (10.8 s, 1.4-21.0) |
| single-lost-reply | L1 | 11/12 (8.7 s, 1.5-15.7) | 12/12 (16.7 s, 13.7-20.7) | 11/12 (8.7 s, 1.5-15.7) |
| held-outcome | L1 | 9/12 (7.7 s, 3.3-22.6) | 12/12 (16.4 s, 13.7-19.8) | 10/12 (10.2 s, 3.3-16.2) |
| single-lost-outcome | L1 | 11/12 (17.0 s, 5.4-20.8) | 12/12 (16.7 s, 13.0-22.5) | 12/12 (15.8 s, 5.4-18.4) |
| consumer-held-request | L1 | 10/12 (13.1 s, 6.2-17.7) | 12/12 (18.7 s, 14.6-20.1) | 10/12 (13.1 s, 6.2-17.7) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 46/48 (9.0 s, 0.7-52.8) | 24/48 (11.3 s, 5.5-20.8) | 46/48 (9.0 s, 0.7-20.8) |
| item-level | L1 | 64/72 (10.3 s, 1.4-22.6) | 72/72 (17.6 s, 13.0-22.5) | 67/72 (11.0 s, 1.4-21.0) |
| item-level without the malformed message | L1 | 52/60 (10.2 s, 1.4-22.6) | 60/60 (17.4 s, 13.0-22.5) | 55/60 (11.6 s, 1.4-21.0) |
| four outbox item faults | L1 | 42/48 (10.1 s, 1.4-22.6) | 48/48 (16.8 s, 13.0-22.5) | 45/48 (10.2 s, 1.4-21.0) |
| broker-unavailable | L2 | 12/12 (6.7 s, 4.6-10.6) | 12/12 (9.3 s, 4.9-13.3) | 12/12 (6.7 s, 4.6-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 12/12 (10.0 s, 8.0-14.2) | 0/12 | 12/12 (10.0 s, 8.0-14.2) |
| content-media-packet-drop | L2 | 12/12 (12.0 s, 4.7-30.6) | 0/12 | 12/12 (12.0 s, 4.7-30.6) |
| held-reply | L2 | 7/12 (13.4 s, 2.0-18.4) | 12/12 (17.5 s, 14.9-20.4) | 12/12 (15.5 s, 2.0-20.4) |
| single-lost-reply | L2 | 12/12 (12.5 s, 0.9-19.4) | 12/12 (18.2 s, 13.4-21.1) | 12/12 (12.5 s, 0.9-19.4) |
| held-outcome | L2 | 4/12 (16.5 s, 12.1-19.2) | 12/12 (17.0 s, 14.6-20.5) | 12/12 (16.9 s, 12.1-20.5) |
| single-lost-outcome | L2 | 11/12 (15.1 s, 1.5-20.7) | 12/12 (18.3 s, 13.6-21.5) | 12/12 (14.2 s, 1.5-18.4) |
| consumer-held-request | L2 | 12/12 (16.9 s, 7.3-19.7) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (16.1 s, 7.3-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 48/48 (10.5 s, 4.6-35.6) | 24/48 (10.7 s, 4.9-19.8) | 48/48 (10.4 s, 4.6-30.6) |
| item-level | L2 | 58/72 (13.4 s, 0.9-20.7) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (14.5 s, 0.9-20.5) |
| item-level without the malformed message | L2 | 46/60 (15.4 s, 0.9-20.7) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (15.4 s, 0.9-20.5) |
| four outbox item faults | L2 | 34/48 (14.5 s, 0.9-20.7) | 48/48 (17.5 s, 13.4-21.5) | 48/48 (15.0 s, 0.9-20.5) |
| broker-unavailable | both loads | 24/24 (6.1 s, 3.0-10.6) | 24/24 (9.7 s, 4.9-13.3) | 24/24 (6.1 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 22/24 (9.7 s, 0.7-14.2) | 0/24 | 22/24 (9.7 s, 0.7-14.2) |
| content-media-packet-drop | both loads | 24/24 (10.0 s, 1.9-30.6) | 0/24 | 24/24 (10.0 s, 1.9-30.6) |
| held-reply | both loads | 18/24 (12.0 s, 1.4-18.4) | 24/24 (17.8 s, 14.0-22.0) | 24/24 (14.0 s, 1.4-21.0) |
| single-lost-reply | both loads | 23/24 (10.1 s, 0.9-19.4) | 24/24 (17.0 s, 13.4-21.1) | 23/24 (10.1 s, 0.9-19.4) |
| held-outcome | both loads | 13/24 (15.0 s, 3.3-22.6) | 24/24 (16.9 s, 13.7-20.5) | 22/24 (15.5 s, 3.3-20.5) |
| single-lost-outcome | both loads | 22/24 (16.4 s, 1.5-20.8) | 24/24 (17.3 s, 13.0-22.5) | 24/24 (14.4 s, 1.5-18.4) |
| consumer-held-request | both loads | 22/24 (14.9 s, 6.2-19.7) | 24/24 (17.6 s, 14.4-22.2) | 22/24 (14.6 s, 6.2-19.7) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 94/96 (10.0 s, 0.7-52.8) | 48/96 (10.8 s, 4.9-20.8) | 94/96 (9.9 s, 0.7-30.6) |
| item-level | both loads | 122/144 (11.7 s, 0.9-22.6) | 144/144 (17.5 s, 13.0-22.5) | 139/144 (13.0 s, 0.9-21.0) |
| item-level without the malformed message | both loads | 98/120 (13.4 s, 0.9-22.6) | 120/120 (17.4 s, 13.0-22.5) | 115/120 (14.3 s, 0.9-21.0) |
| four outbox item faults | both loads | 76/96 (12.2 s, 0.9-22.6) | 96/96 (17.1 s, 13.0-22.5) | 93/96 (14.1 s, 0.9-21.0) |

False alarms, all loads, all fault-free time:
  conventional               k=7 in 21.61 h: 0.32/h [0.13, 0.67] (two-sided, exact), runs with an alarm 7 of 288
  reliability alone          k=0 in 21.61 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 288
  extension                  k=7 in 21.61 h: 0.32/h [0.13, 0.67] (two-sided, exact), runs with an alarm 7 of 288
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: thresholds, flow balance variant (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12/12 (5.7 s, 3.0-9.0) | 12/12 (10.5 s, 5.5-13.0) | 12/12 (5.7 s, 3.0-9.0) |
| content-db-lock | L1 | 12/12 (30.7 s, 23.8-52.8) | 12/12 (12.6 s, 10.6-20.8) | 12/12 (12.6 s, 10.6-20.8) |
| media-pod-replacement | L1 | 3/12 (10.7 s, 10.6-15.4) | 0/12 | 3/12 (10.7 s, 10.6-15.4) |
| content-media-packet-drop | L1 | 12/12 (25.9 s, 18.9-36.3) | 0/12 | 12/12 (25.9 s, 18.9-36.3) |
| held-reply | L1 | 0/12 | 12/12 (17.9 s, 14.0-22.0) | 12/12 (17.9 s, 14.0-22.0) |
| single-lost-reply | L1 | 0/12 | 12/12 (16.7 s, 13.7-20.7) | 12/12 (16.7 s, 13.7-20.7) |
| held-outcome | L1 | 0/12 | 12/12 (16.4 s, 13.7-19.8) | 12/12 (16.4 s, 13.7-19.8) |
| single-lost-outcome | L1 | 0/12 | 12/12 (16.7 s, 13.0-22.5) | 12/12 (16.7 s, 13.0-22.5) |
| consumer-held-request | L1 | 12/12 (18.8 s, 14.4-21.2) | 12/12 (18.7 s, 14.6-20.1) | 12/12 (18.2 s, 14.4-20.1) |
| malformed-message | L1 | 12/12 (10.7 s, 6.8-14.2) | 12/12 (18.6 s, 15.4-22.2) | 12/12 (10.7 s, 6.8-14.2) |
| component-level | L1 | 39/48 (21.4 s, 3.0-52.8) | 24/48 (11.3 s, 5.5-20.8) | 39/48 (12.5 s, 3.0-36.3) |
| item-level | L1 | 24/72 (14.3 s, 6.8-21.2) | 72/72 (17.6 s, 13.0-22.5) | 72/72 (16.5 s, 6.8-22.5) |
| item-level without the malformed message | L1 | 12/60 (18.8 s, 14.4-21.2) | 60/60 (17.4 s, 13.0-22.5) | 60/60 (17.2 s, 13.0-22.5) |
| four outbox item faults | L1 | 0/48 | 48/48 (16.8 s, 13.0-22.5) | 48/48 (16.8 s, 13.0-22.5) |
| broker-unavailable | L2 | 12/12 (6.7 s, 4.6-10.6) | 12/12 (9.3 s, 4.9-13.3) | 12/12 (6.7 s, 4.6-10.6) |
| content-db-lock | L2 | 12/12 (28.3 s, 22.8-35.6) | 12/12 (13.2 s, 9.5-19.8) | 12/12 (13.2 s, 9.5-19.8) |
| media-pod-replacement | L2 | 7/12 (13.0 s, 8.7-19.7) | 0/12 | 7/12 (13.0 s, 8.7-19.7) |
| content-media-packet-drop | L2 | 12/12 (26.1 s, 18.8-34.2) | 0/12 | 12/12 (26.1 s, 18.8-34.2) |
| held-reply | L2 | 0/12 | 12/12 (17.5 s, 14.9-20.4) | 12/12 (17.5 s, 14.9-20.4) |
| single-lost-reply | L2 | 0/12 | 12/12 (18.2 s, 13.4-21.1) | 12/12 (18.2 s, 13.4-21.1) |
| held-outcome | L2 | 0/12 | 12/12 (17.0 s, 14.6-20.5) | 12/12 (17.0 s, 14.6-20.5) |
| single-lost-outcome | L2 | 0/12 | 12/12 (18.3 s, 13.6-21.5) | 12/12 (18.3 s, 13.6-21.5) |
| consumer-held-request | L2 | 12/12 (17.8 s, 14.8-22.5) | 12/12 (17.3 s, 14.4-22.2) | 12/12 (17.2 s, 14.4-19.7) |
| malformed-message | L2 | 12/12 (8.5 s, 5.7-10.2) | 12/12 (17.5 s, 15.0-20.2) | 12/12 (8.5 s, 5.7-10.2) |
| component-level | L2 | 43/48 (22.2 s, 4.6-35.6) | 24/48 (10.7 s, 4.9-19.8) | 43/48 (13.0 s, 4.6-34.2) |
| item-level | L2 | 24/72 (12.5 s, 5.7-22.5) | 72/72 (17.4 s, 13.4-22.2) | 72/72 (17.0 s, 5.7-21.5) |
| item-level without the malformed message | L2 | 12/60 (17.8 s, 14.8-22.5) | 60/60 (17.4 s, 13.4-22.2) | 60/60 (17.3 s, 13.4-21.5) |
| four outbox item faults | L2 | 0/48 | 48/48 (17.5 s, 13.4-21.5) | 48/48 (17.5 s, 13.4-21.5) |
| broker-unavailable | both loads | 24/24 (6.1 s, 3.0-10.6) | 24/24 (9.7 s, 4.9-13.3) | 24/24 (6.1 s, 3.0-10.6) |
| content-db-lock | both loads | 24/24 (30.2 s, 22.8-52.8) | 24/24 (12.8 s, 9.5-20.8) | 24/24 (12.8 s, 9.5-20.8) |
| media-pod-replacement | both loads | 10/24 (12.6 s, 8.7-19.7) | 0/24 | 10/24 (12.6 s, 8.7-19.7) |
| content-media-packet-drop | both loads | 24/24 (26.1 s, 18.8-36.3) | 0/24 | 24/24 (26.1 s, 18.8-36.3) |
| held-reply | both loads | 0/24 | 24/24 (17.8 s, 14.0-22.0) | 24/24 (17.8 s, 14.0-22.0) |
| single-lost-reply | both loads | 0/24 | 24/24 (17.0 s, 13.4-21.1) | 24/24 (17.0 s, 13.4-21.1) |
| held-outcome | both loads | 0/24 | 24/24 (16.9 s, 13.7-20.5) | 24/24 (16.9 s, 13.7-20.5) |
| single-lost-outcome | both loads | 0/24 | 24/24 (17.3 s, 13.0-22.5) | 24/24 (17.3 s, 13.0-22.5) |
| consumer-held-request | both loads | 24/24 (18.7 s, 14.4-22.5) | 24/24 (17.6 s, 14.4-22.2) | 24/24 (17.4 s, 14.4-20.1) |
| malformed-message | both loads | 24/24 (9.2 s, 5.7-14.2) | 24/24 (18.1 s, 15.0-22.2) | 24/24 (9.2 s, 5.7-14.2) |
| component-level | both loads | 82/96 (21.8 s, 3.0-52.8) | 48/96 (10.8 s, 4.9-20.8) | 82/96 (12.8 s, 3.0-36.3) |
| item-level | both loads | 48/144 (14.3 s, 5.7-22.5) | 144/144 (17.5 s, 13.0-22.5) | 144/144 (16.7 s, 5.7-22.5) |
| item-level without the malformed message | both loads | 24/120 (18.7 s, 14.4-22.5) | 120/120 (17.4 s, 13.0-22.5) | 120/120 (17.3 s, 13.0-22.5) |
| four outbox item faults | both loads | 0/96 | 96/96 (17.1 s, 13.0-22.5) | 96/96 (17.1 s, 13.0-22.5) |

False alarms, all loads, all fault-free time:
  conventional               k=4 in 21.61 h: 0.19/h [0.05, 0.47] (two-sided, exact), runs with an alarm 4 of 288
  reliability alone          k=0 in 21.61 h: 0.00/h [0.00, 0.14] (one-sided, 3.00/T), runs with an alarm 0 of 288
  extension                  k=4 in 21.61 h: 0.19/h [0.05, 0.47] (two-sided, exact), runs with an alarm 4 of 288
Bursts with an alarm, both loads: conventional 8 of 24, reliability alone 0 of 24, extension 8 of 24, conventional against reliability alone: 0.0078125

== Detection: forest, two-largest (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension | extension without counts |
|---|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (10.0 s) | 12.0/12 [12-12] (9.8 s) | 12.0/12 [12-12] (7.0 s) | 12.0/12 [12-12] (8.8 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (37.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (22.3 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [0-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.0 s) | 11.0/12 [10-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.6 s) | 12.0/12 [11-12] (11.6 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.5 s) | 12.0/12 [11-12] (12.5 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [10-12] (10.2 s) | 11.0/12 [10-12] (10.2 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.7 s) | 12.0/12 [12-12] (13.7 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 8.0/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) | 8.0/12 [5-12] (16.8 s) |
| component-level | L1 | 46.0/48 [45-47] (10.5 s) | 25.0/48 [24-25] (11.7 s) | 46.0/48 [45-47] (9.9 s) | 46.0/48 [45-47] (10.4 s) |
| item-level | L1 | 53.5/72 [36-60] (13.1 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) | 65.0/72 [62-68] (12.2 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 60.0/60 [60-60] (14.2 s) | 57.0/60 [55-58] (12.0 s) | 57.0/60 [55-58] (12.0 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.0 s) | 47.0/48 [45-48] (12.0 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (13.0 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (11.0 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (21.1 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 1.0/12 [0-2] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 12.0/12 [12-12] (14.1 s) | 12.0/12 [12-12] (14.1 s) | 12.0/12 [12-12] (14.1 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 12.0/12 [12-12] (12.8 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| malformed-message | L2 | 5.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) | 5.0/12 [1-11] (17.1 s) |
| component-level | L2 | 48.0/48 [48-48] (12.4 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) | 48.0/48 [48-48] (11.7 s) |
| item-level | L2 | 30.0/72 [25-36] (16.4 s) | 72.0/72 [72-72] (14.2 s) | 72.0/72 [72-72] (13.9 s) | 65.0/72 [61-71] (13.4 s) |
| item-level without the malformed message | L2 | 25.0/60 [20-30] (15.2 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 48.0/48 [48-48] (13.5 s) | 48.0/48 [48-48] (13.4 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (10.8 s) | 24.0/24 [24-24] (9.4 s) | 24.0/24 [24-24] (8.3 s) | 24.0/24 [24-24] (10.4 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (33.1 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (21.3 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 1.0/24 [0-1] (56.3 s) | 23.0/24 [23-23] (10.5 s) | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (5.6 s) | 23.0/24 [22-24] (5.6 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.7 s) | 24.0/24 [23-24] (12.7 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 9.0/24 [3-11] (9.6 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [22-24] (12.6 s) | 23.0/24 [22-24] (12.6 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 24.0/24 [24-24] (15.2 s) | 24.0/24 [24-24] (14.1 s) | 24.0/24 [24-24] (14.1 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 14.0/24 [8-18] (16.9 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) | 14.0/24 [8-18] (16.9 s) |
| component-level | both loads | 94.0/96 [93-95] (11.3 s) | 49.0/96 [48-49] (10.8 s) | 94.0/96 [93-95] (10.3 s) | 94.0/96 [93-95] (10.7 s) |
| item-level | both loads | 83.0/144 [66-96] (14.5 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) | 130.0/144 [125-135] (13.1 s) |
| item-level without the malformed message | both loads | 68.5/120 [50-78] (13.5 s) | 120.0/120 [120-120] (13.7 s) | 117.0/120 [115-118] (12.7 s) | 117.0/120 [115-118] (12.7 s) |
| four outbox item faults | both loads | 53.0/96 [35-61] (14.9 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 6 to 12, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 3.0, 2 to 6, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 12.0, 9 to 15, 20 of 20 configurations with an alarm
  extension without counts   k per configuration: median 12.0, 9 to 15, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension | extension without counts |
|---|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (10.0 s) | 12.0/12 [12-12] (10.5 s) | 12.0/12 [12-12] (9.2 s) | 12.0/12 [12-12] (10.0 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (37.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [11-12] (37.3 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [11-12] (5.0 s) | 11.0/12 [11-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (20.8 s) | 12.0/12 [11-12] (15.8 s) | 12.0/12 [11-12] (16.3 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 8.0/12 [4-12] (46.8 s) | 12.0/12 [10-12] (13.6 s) | 12.0/12 [10-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [10-12] (15.5 s) | 10.0/12 [7-12] (11.2 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 0.0/12 [0-0] | 9.5/12 [3-11] (17.4 s) | 9.5/12 [3-11] (17.4 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-3] (42.7 s) | 10.0/12 [9-10] (11.3 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 8.0/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) | 8.0/12 [5-12] (16.8 s) |
| component-level | L1 | 46.0/48 [45-47] (10.5 s) | 24.0/48 [24-24] (11.3 s) | 46.0/48 [46-47] (10.1 s) | 46.0/48 [45-47] (10.5 s) |
| item-level | L1 | 53.5/72 [36-60] (13.1 s) | 45.0/72 [41-51] (21.2 s) | 66.0/72 [58-67] (15.0 s) | 60.0/72 [52-66] (13.8 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 33.0/60 [29-39] (22.9 s) | 54.0/60 [46-55] (13.9 s) | 53.0/60 [43-55] (13.7 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 32.0/48 [28-36] (22.8 s) | 44.0/48 [37-45] (15.1 s) | 43.0/48 [34-45] (15.1 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (13.0 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (11.9 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (31.1 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (18.0 s) | 12.0/12 [12-12] (18.0 s) | 12.0/12 [12-12] (18.0 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (35.8 s) | 12.0/12 [12-12] (16.8 s) | 12.0/12 [12-12] (16.8 s) |
| held-outcome | L2 | 1.0/12 [0-2] (42.6 s) | 12.0/12 [12-12] (20.9 s) | 12.0/12 [12-12] (20.8 s) | 12.0/12 [12-12] (23.0 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 0.0/12 [0-0] | 7.0/12 [5-9] (18.9 s) | 7.0/12 [5-9] (18.9 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 11.0/12 [9-12] (32.3 s) | 12.0/12 [11-12] (17.3 s) | 12.0/12 [11-12] (17.3 s) |
| malformed-message | L2 | 5.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) | 5.0/12 [1-11] (17.1 s) |
| component-level | L2 | 48.0/48 [48-48] (12.4 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) | 48.0/48 [48-48] (12.1 s) |
| item-level | L2 | 30.0/72 [25-36] (16.4 s) | 59.0/72 [57-60] (21.3 s) | 67.0/72 [65-69] (18.0 s) | 60.0/72 [55-66] (18.2 s) |
| item-level without the malformed message | L2 | 25.0/60 [20-30] (15.2 s) | 47.0/60 [45-48] (24.2 s) | 55.0/60 [53-57] (18.5 s) | 55.0/60 [53-57] (18.7 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 36.0/48 [36-36] (21.7 s) | 43.0/48 [41-45] (18.8 s) | 43.0/48 [41-45] (19.0 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (10.8 s) | 24.0/24 [24-24] (9.7 s) | 24.0/24 [24-24] (9.2 s) | 24.0/24 [24-24] (10.5 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (33.1 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [23-24] (32.1 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.5 s) | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [23-24] (5.5 s) | 23.0/24 [23-24] (5.5 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (18.7 s) | 24.0/24 [23-24] (17.0 s) | 24.0/24 [23-24] (17.7 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 20.0/24 [16-24] (40.3 s) | 24.0/24 [22-24] (15.0 s) | 24.0/24 [22-24] (15.0 s) |
| held-outcome | both loads | 9.0/24 [3-11] (9.6 s) | 24.0/24 [24-24] (21.1 s) | 23.0/24 [22-24] (19.2 s) | 22.0/24 [19-24] (20.5 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 0.0/24 [0-0] | 16.0/24 [8-20] (17.5 s) | 16.0/24 [8-20] (17.5 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 12.0/24 [10-14] (32.3 s) | 22.0/24 [20-22] (13.4 s) | 22.0/24 [20-22] (13.4 s) |
| malformed-message | both loads | 14.0/24 [8-18] (16.9 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) | 14.0/24 [8-18] (16.9 s) |
| component-level | both loads | 94.0/96 [93-95] (11.3 s) | 48.0/96 [48-48] (10.8 s) | 94.0/96 [94-95] (10.4 s) | 94.0/96 [93-95] (11.0 s) |
| item-level | both loads | 83.0/144 [66-96] (14.5 s) | 104.0/144 [98-110] (21.2 s) | 132.5/144 [124-136] (16.9 s) | 120.5/144 [110-129] (16.9 s) |
| item-level without the malformed message | both loads | 68.5/120 [50-78] (13.5 s) | 80.0/120 [74-86] (23.2 s) | 108.5/120 [100-112] (16.7 s) | 107.5/120 [97-112] (16.7 s) |
| four outbox item faults | both loads | 53.0/96 [35-61] (14.9 s) | 68.0/96 [64-72] (22.4 s) | 87.0/96 [79-90] (17.0 s) | 86.0/96 [77-90] (17.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 6 to 12, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 1.0, 0 to 2, 14 of 20 configurations with an alarm
  extension                  k per configuration: median 10.0, 7 to 13, 20 of 20 configurations with an alarm
  extension without counts   k per configuration: median 10.0, 7 to 13, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, two-largest, not scored (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (17.0 s) | 12.0/12 [12-12] (9.8 s) | 12.0/12 [12-12] (7.4 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [0-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.6 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.5 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [10-12] (10.2 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.7 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 9.5/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 46.0/48 [45-47] (11.4 s) | 25.0/48 [24-25] (11.7 s) | 46.0/48 [45-47] (10.0 s) |
| item-level | L1 | 55.0/72 [36-59] (13.3 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 60.0/60 [60-60] (14.1 s) | 57.0/60 [55-58] (12.0 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.0 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (19.7 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 1.0/12 [0-2] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 12.0/12 [12-12] (14.1 s) | 12.0/12 [12-12] (14.1 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 12.0/12 [12-12] (12.8 s) | 12.0/12 [12-12] (12.6 s) |
| malformed-message | L2 | 6.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 48.0/48 [48-48] (14.0 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) |
| item-level | L2 | 30.0/72 [23-36] (16.3 s) | 72.0/72 [72-72] (14.2 s) | 72.0/72 [72-72] (13.9 s) |
| item-level without the malformed message | L2 | 24.0/60 [20-30] (15.2 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 48.0/48 [48-48] (13.5 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (18.6 s) | 24.0/24 [24-24] (9.4 s) | 24.0/24 [24-24] (8.3 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (32.3 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 1.0/24 [0-1] (56.3 s) | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (5.6 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.4 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 8.5/24 [3-11] (9.0 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [22-24] (12.6 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 24.0/24 [24-24] (15.2 s) | 24.0/24 [24-24] (14.1 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 15.0/24 [11-21] (17.0 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 94.0/96 [93-95] (13.8 s) | 49.0/96 [48-49] (10.8 s) | 94.0/96 [93-95] (10.3 s) |
| item-level | both loads | 85.0/144 [64-94] (14.9 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) |
| item-level without the malformed message | both loads | 68.5/120 [51-78] (13.5 s) | 120.0/120 [120-120] (13.7 s) | 117.0/120 [115-118] (12.7 s) |
| four outbox item faults | both loads | 52.5/96 [36-61] (14.9 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 10.0, 6 to 13, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 2.5, 1 to 7, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 12.5, 9 to 16, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain, not scored (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (17.0 s) | 12.0/12 [12-12] (10.5 s) | 12.0/12 [12-12] (9.2 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (35.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [11-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (20.7 s) | 12.0/12 [11-12] (15.8 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 8.0/12 [6-12] (47.7 s) | 12.0/12 [11-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [10-12] (15.5 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 0.0/12 [0-0] | 9.5/12 [3-11] (17.4 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-4] (42.7 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 9.5/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 46.0/48 [45-47] (11.4 s) | 24.0/48 [24-24] (11.3 s) | 46.0/48 [46-47] (10.1 s) |
| item-level | L1 | 55.0/72 [36-59] (13.3 s) | 45.0/72 [43-52] (21.2 s) | 66.0/72 [58-67] (15.0 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 33.0/60 [31-40] (22.7 s) | 54.0/60 [46-55] (13.9 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 32.0/48 [30-36] (22.7 s) | 44.0/48 [37-45] (15.1 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (19.7 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (18.0 s) | 12.0/12 [12-12] (18.0 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (36.1 s) | 12.0/12 [12-12] (16.8 s) |
| held-outcome | L2 | 1.0/12 [0-2] (42.6 s) | 12.0/12 [12-12] (20.8 s) | 12.0/12 [12-12] (20.6 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 0.0/12 [0-0] | 7.0/12 [5-9] (18.9 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 12.0/12 [8-12] (32.9 s) | 12.0/12 [10-12] (17.3 s) |
| malformed-message | L2 | 6.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 48.0/48 [48-48] (14.0 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) |
| item-level | L2 | 30.0/72 [23-36] (16.3 s) | 60.0/72 [56-60] (21.0 s) | 67.0/72 [64-69] (18.0 s) |
| item-level without the malformed message | L2 | 24.0/60 [20-30] (15.2 s) | 48.0/60 [44-48] (24.2 s) | 55.0/60 [52-57] (18.4 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 36.0/48 [36-36] (21.3 s) | 43.0/48 [41-45] (18.4 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (18.6 s) | 24.0/24 [24-24] (9.7 s) | 24.0/24 [24-24] (9.2 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (32.3 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [23-24] (5.5 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (18.6 s) | 24.0/24 [23-24] (17.0 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 20.0/24 [18-24] (40.9 s) | 24.0/24 [23-24] (15.0 s) |
| held-outcome | both loads | 8.5/24 [3-11] (9.0 s) | 24.0/24 [24-24] (21.0 s) | 23.0/24 [22-24] (19.2 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 0.0/24 [0-0] | 16.0/24 [8-20] (17.5 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 13.0/24 [9-15] (33.3 s) | 22.0/24 [19-22] (13.5 s) |
| malformed-message | both loads | 15.0/24 [11-21] (17.0 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 94.0/96 [93-95] (13.8 s) | 48.0/96 [48-48] (10.8 s) | 94.0/96 [94-95] (10.4 s) |
| item-level | both loads | 85.0/144 [64-94] (14.9 s) | 104.5/144 [99-111] (21.2 s) | 132.5/144 [125-136] (16.9 s) |
| item-level without the malformed message | both loads | 68.5/120 [51-78] (13.5 s) | 80.5/120 [75-87] (23.1 s) | 108.5/120 [101-112] (16.6 s) |
| four outbox item faults | both loads | 52.5/96 [36-61] (14.9 s) | 68.0/96 [66-72] (22.3 s) | 87.0/96 [80-90] (17.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 10.0, 6 to 13, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 1.0, 0 to 2, 16 of 20 configurations with an alarm
  extension                  k per configuration: median 10.5, 7 to 14, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

== Detection: single forest, two-largest (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 1.0/12 [0-3] (59.2 s) | 12.0/12 [12-12] (10.4 s) | 9.0/12 [5-11] (30.4 s) |
| content-db-lock | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.6 s) | 0.0/12 [0-4] (41.8 s) |
| media-pod-replacement | L1 | 0.0/12 [0-0] | 1.0/12 [0-1] (56.3 s) | 0.0/12 [0-0] |
| content-media-packet-drop | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| held-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.7 s) | 0.0/12 [0-0] |
| single-lost-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.6 s) | 0.0/12 [0-0] |
| held-outcome | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (14.2 s) | 0.0/12 [0-0] |
| single-lost-outcome | L1 | 0.5/12 [0-1] (23.0 s) | 12.0/12 [12-12] (16.6 s) | 0.5/12 [0-1] (23.0 s) |
| consumer-held-request | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (14.0 s) | 0.0/12 [0-0] |
| malformed-message | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (18.6 s) | 0.0/12 [0-0] |
| component-level | L1 | 1.0/48 [0-3] (59.2 s) | 25.0/48 [24-25] (11.7 s) | 9.5/48 [5-15] (30.5 s) |
| item-level | L1 | 0.5/72 [0-1] (23.0 s) | 72.0/72 [72-72] (14.9 s) | 0.5/72 [0-1] (23.0 s) |
| item-level without the malformed message | L1 | 0.5/60 [0-1] (23.0 s) | 60.0/60 [60-60] (14.1 s) | 0.5/60 [0-1] (23.0 s) |
| four outbox item faults | L1 | 0.5/48 [0-1] (23.0 s) | 48.0/48 [48-48] (14.0 s) | 0.5/48 [0-1] (23.0 s) |
| broker-unavailable | L2 | 10.0/12 [5-12] (30.7 s) | 12.0/12 [12-12] (9.7 s) | 12.0/12 [12-12] (24.0 s) |
| content-db-lock | L2 | 7.0/12 [2-11] (36.8 s) | 12.0/12 [12-12] (13.2 s) | 11.5/12 [8-12] (33.8 s) |
| media-pod-replacement | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L2 | 4.0/12 [2-8] (38.1 s) | 0.0/12 [0-0] | 5.0/12 [1-10] (38.3 s) |
| held-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.2 s) | 0.0/12 [0-1] (22.9 s) |
| single-lost-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (13.9 s) | 0.0/12 [0-0] |
| held-outcome | L2 | 0.0/12 [0-1] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 1.0/12 [0-1] (37.6 s) |
| single-lost-outcome | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (16.2 s) | 0.0/12 [0-0] |
| consumer-held-request | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (12.8 s) | 0.0/12 [0-0] |
| malformed-message | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (17.5 s) | 0.0/12 [0-0] |
| component-level | L2 | 20.0/48 [9-30] (34.4 s) | 24.0/48 [24-24] (11.4 s) | 27.5/48 [21-34] (30.4 s) |
| item-level | L2 | 0.0/72 [0-1] (42.6 s) | 72.0/72 [72-72] (14.5 s) | 1.0/72 [0-2] (37.6 s) |
| item-level without the malformed message | L2 | 0.0/60 [0-1] (42.6 s) | 60.0/60 [60-60] (13.6 s) | 1.0/60 [0-2] (37.6 s) |
| four outbox item faults | L2 | 0.0/48 [0-1] (42.6 s) | 48.0/48 [48-48] (13.7 s) | 1.0/48 [0-2] (37.6 s) |
| broker-unavailable | both loads | 11.0/24 [6-15] (31.4 s) | 24.0/24 [24-24] (9.8 s) | 21.0/24 [17-23] (25.4 s) |
| content-db-lock | both loads | 7.0/24 [2-11] (36.8 s) | 24.0/24 [24-24] (12.8 s) | 12.0/24 [8-16] (34.3 s) |
| media-pod-replacement | both loads | 0.0/24 [0-0] | 1.0/24 [0-1] (56.3 s) | 0.0/24 [0-0] |
| content-media-packet-drop | both loads | 4.0/24 [2-8] (38.1 s) | 0.0/24 [0-0] | 5.0/24 [1-10] (38.3 s) |
| held-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (13.0 s) | 0.0/24 [0-1] (22.9 s) |
| single-lost-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (13.6 s) | 0.0/24 [0-0] |
| held-outcome | both loads | 0.0/24 [0-1] (42.6 s) | 24.0/24 [24-24] (14.1 s) | 1.0/24 [0-1] (37.6 s) |
| single-lost-outcome | both loads | 0.5/24 [0-1] (23.0 s) | 24.0/24 [24-24] (16.2 s) | 0.5/24 [0-1] (23.0 s) |
| consumer-held-request | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (14.0 s) | 0.0/24 [0-0] |
| malformed-message | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (18.1 s) | 0.0/24 [0-0] |
| component-level | both loads | 21.5/96 [10-32] (34.6 s) | 49.0/96 [48-49] (11.5 s) | 37.5/96 [26-48] (30.4 s) |
| item-level | both loads | 1.0/144 [0-1] (23.0 s) | 144.0/144 [144-144] (14.7 s) | 1.5/144 [1-2] (32.8 s) |
| item-level without the malformed message | both loads | 1.0/120 [0-1] (23.0 s) | 120.0/120 [120-120] (13.9 s) | 1.5/120 [1-2] (32.8 s) |
| four outbox item faults | both loads | 1.0/96 [0-1] (23.0 s) | 96.0/96 [96-96] (13.9 s) | 1.5/96 [1-2] (32.8 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 6.0, 5 to 8, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 3.0, 1 to 5, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 6.0, 5 to 9, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 12.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.001953125

== Detection: single forest, plain (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 1.0/12 [0-3] (59.2 s) | 12.0/12 [12-12] (14.3 s) | 12.0/12 [9-12] (25.4 s) |
| content-db-lock | L1 | 0.0/12 [0-0] | 12.0/12 [11-12] (29.7 s) | 1.0/12 [0-4] (36.3 s) |
| media-pod-replacement | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-2] (34.0 s) |
| held-reply | L1 | 0.0/12 [0-0] | 12.0/12 [12-12] (22.3 s) | 0.0/12 [0-0] |
| single-lost-reply | L1 | 0.0/12 [0-0] | 7.0/12 [4-12] (46.8 s) | 0.0/12 [0-0] |
| held-outcome | L1 | 0.0/12 [0-0] | 11.0/12 [11-11] (21.5 s) | 0.0/12 [0-1] (20.6 s) |
| single-lost-outcome | L1 | 0.5/12 [0-1] (23.0 s) | 0.0/12 [0-0] | 0.0/12 [0-1] (23.0 s) |
| consumer-held-request | L1 | 0.0/12 [0-0] | 1.0/12 [1-2] (42.7 s) | 0.0/12 [0-0] |
| malformed-message | L1 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| component-level | L1 | 1.0/48 [0-3] (59.2 s) | 24.0/48 [23-24] (22.6 s) | 12.0/48 [9-16] (26.9 s) |
| item-level | L1 | 0.5/72 [0-1] (23.0 s) | 31.0/72 [28-37] (23.0 s) | 1.0/72 [0-2] (23.0 s) |
| item-level without the malformed message | L1 | 0.5/60 [0-1] (23.0 s) | 31.0/60 [28-37] (23.0 s) | 1.0/60 [0-2] (23.0 s) |
| four outbox item faults | L1 | 0.5/48 [0-1] (23.0 s) | 30.0/48 [27-35] (22.8 s) | 1.0/48 [0-2] (23.0 s) |
| broker-unavailable | L2 | 10.0/12 [5-12] (30.7 s) | 12.0/12 [12-12] (11.0 s) | 12.0/12 [12-12] (20.1 s) |
| content-db-lock | L2 | 7.0/12 [2-11] (36.8 s) | 12.0/12 [12-12] (21.4 s) | 12.0/12 [8-12] (33.8 s) |
| media-pod-replacement | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| content-media-packet-drop | L2 | 4.0/12 [2-8] (38.1 s) | 0.0/12 [0-0] | 3.0/12 [0-6] (36.4 s) |
| held-reply | L2 | 0.0/12 [0-0] | 12.0/12 [12-12] (19.0 s) | 0.0/12 [0-1] (22.9 s) |
| single-lost-reply | L2 | 0.0/12 [0-0] | 12.0/12 [10-12] (39.9 s) | 0.0/12 [0-0] |
| held-outcome | L2 | 0.0/12 [0-1] (42.6 s) | 12.0/12 [12-12] (21.4 s) | 1.0/12 [1-1] (37.6 s) |
| single-lost-outcome | L2 | 0.0/12 [0-0] | 0.0/12 [0-0] | 0.0/12 [0-0] |
| consumer-held-request | L2 | 0.0/12 [0-0] | 10.0/12 [6-12] (35.0 s) | 0.0/12 [0-0] |
| malformed-message | L2 | 0.0/12 [0-0] | 1.0/12 [0-3] (16.1 s) | 0.0/12 [0-0] |
| component-level | L2 | 20.0/48 [9-30] (34.4 s) | 24.0/48 [24-24] (15.2 s) | 27.0/48 [20-30] (29.0 s) |
| item-level | L2 | 0.0/72 [0-1] (42.6 s) | 46.5/72 [41-51] (24.5 s) | 1.0/72 [1-2] (32.6 s) |
| item-level without the malformed message | L2 | 0.0/60 [0-1] (42.6 s) | 46.0/60 [41-48] (24.5 s) | 1.0/60 [1-2] (32.6 s) |
| four outbox item faults | L2 | 0.0/48 [0-1] (42.6 s) | 36.0/48 [34-36] (22.3 s) | 1.0/48 [1-2] (32.6 s) |
| broker-unavailable | both loads | 11.0/24 [6-15] (31.4 s) | 24.0/24 [24-24] (12.4 s) | 24.0/24 [21-24] (22.2 s) |
| content-db-lock | both loads | 7.0/24 [2-11] (36.8 s) | 24.0/24 [23-24] (25.8 s) | 12.0/24 [8-16] (34.3 s) |
| media-pod-replacement | both loads | 0.0/24 [0-0] | 0.0/24 [0-0] | 0.0/24 [0-0] |
| content-media-packet-drop | both loads | 4.0/24 [2-8] (38.1 s) | 0.0/24 [0-0] | 3.0/24 [0-7] (36.4 s) |
| held-reply | both loads | 0.0/24 [0-0] | 24.0/24 [24-24] (19.8 s) | 0.0/24 [0-1] (22.9 s) |
| single-lost-reply | both loads | 0.0/24 [0-0] | 18.0/24 [16-24] (43.5 s) | 0.0/24 [0-0] |
| held-outcome | both loads | 0.0/24 [0-1] (42.6 s) | 23.0/24 [23-23] (21.7 s) | 1.0/24 [1-2] (32.6 s) |
| single-lost-outcome | both loads | 0.5/24 [0-1] (23.0 s) | 0.0/24 [0-0] | 0.0/24 [0-1] (23.0 s) |
| consumer-held-request | both loads | 0.0/24 [0-0] | 11.0/24 [7-14] (37.3 s) | 0.0/24 [0-0] |
| malformed-message | both loads | 0.0/24 [0-0] | 1.0/24 [0-3] (16.1 s) | 0.0/24 [0-0] |
| component-level | both loads | 21.5/96 [10-32] (34.6 s) | 48.0/96 [47-48] (17.9 s) | 40.0/96 [29-45] (27.2 s) |
| item-level | both loads | 1.0/144 [0-1] (23.0 s) | 77.0/144 [71-84] (23.3 s) | 2.0/144 [1-3] (27.8 s) |
| item-level without the malformed message | both loads | 1.0/120 [0-1] (23.0 s) | 77.0/120 [70-84] (23.5 s) | 2.0/120 [1-3] (27.8 s) |
| four outbox item faults | both loads | 1.0/96 [0-1] (23.0 s) | 65.0/96 [63-71] (22.6 s) | 2.0/96 [1-3] (27.8 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 6.0, 5 to 8, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 1.0, 0 to 1, 15 of 20 configurations with an alarm
  extension                  k per configuration: median 6.0, 5 to 7, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 12.0 of 24, reliability alone 0.0 of 24, extension 13.0 of 24, conventional against reliability alone: 0.001953125

== Detection: forest, two-largest, own two rows (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (10.0 s) | 12.0/12 [12-12] (9.8 s) | 12.0/12 [12-12] (7.0 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (37.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 1.0/12 [0-1] (56.3 s) | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [10-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (12.7 s) | 12.0/12 [11-12] (11.6 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 12.0/12 [12-12] (13.6 s) | 12.0/12 [11-12] (12.5 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (14.4 s) | 11.0/12 [10-12] (11.6 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 12.0/12 [12-12] (16.6 s) | 12.0/12 [12-12] (13.7 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 12.0/12 [12-12] (14.1 s) | 10.0/12 [10-10] (11.3 s) |
| malformed-message | L1 | 8.0/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 46.0/48 [45-47] (10.5 s) | 25.0/48 [24-25] (11.7 s) | 46.0/48 [45-47] (9.9 s) |
| item-level | L1 | 53.5/72 [36-60] (13.1 s) | 72.0/72 [72-72] (14.9 s) | 69.0/72 [67-70] (12.5 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 60.0/60 [60-60] (14.2 s) | 57.0/60 [55-58] (12.1 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 48.0/48 [48-48] (14.0 s) | 47.0/48 [45-48] (12.1 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (13.0 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (13.9 s) | 12.0/12 [12-12] (13.1 s) |
| held-outcome | L2 | 0.5/12 [0-2] (42.6 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 12.0/12 [12-12] (14.1 s) | 12.0/12 [12-12] (14.1 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 12.0/12 [12-12] (12.8 s) | 12.0/12 [12-12] (12.6 s) |
| malformed-message | L2 | 5.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 48.0/48 [48-48] (12.4 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) |
| item-level | L2 | 29.0/72 [25-36] (16.4 s) | 72.0/72 [72-72] (14.2 s) | 72.0/72 [72-72] (13.9 s) |
| item-level without the malformed message | L2 | 24.0/60 [20-30] (15.2 s) | 60.0/60 [60-60] (13.4 s) | 60.0/60 [60-60] (13.4 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 48.0/48 [48-48] (13.5 s) | 48.0/48 [48-48] (13.4 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (10.8 s) | 24.0/24 [24-24] (9.4 s) | 24.0/24 [24-24] (8.3 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (33.1 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 1.0/24 [0-1] (56.3 s) | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [22-24] (5.6 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (13.0 s) | 24.0/24 [23-24] (12.7 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 24.0/24 [24-24] (13.6 s) | 24.0/24 [23-24] (13.1 s) |
| held-outcome | both loads | 8.5/24 [3-11] (8.8 s) | 24.0/24 [24-24] (14.1 s) | 23.0/24 [22-24] (12.6 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 24.0/24 [24-24] (15.2 s) | 24.0/24 [24-24] (14.1 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 24.0/24 [24-24] (13.8 s) | 22.0/24 [22-22] (12.5 s) |
| malformed-message | both loads | 14.0/24 [8-18] (16.9 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 94.0/96 [93-95] (11.3 s) | 49.0/96 [48-49] (10.8 s) | 94.0/96 [93-95] (10.3 s) |
| item-level | both loads | 83.0/144 [66-96] (14.3 s) | 144.0/144 [144-144] (14.5 s) | 141.0/144 [139-142] (13.4 s) |
| item-level without the malformed message | both loads | 68.5/120 [50-78] (13.4 s) | 120.0/120 [120-120] (13.7 s) | 117.0/120 [115-118] (12.8 s) |
| four outbox item faults | both loads | 52.5/96 [35-61] (14.9 s) | 96.0/96 [96-96] (13.8 s) | 95.0/96 [93-96] (13.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 6 to 12, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 3.0, 2 to 6, 20 of 20 configurations with an alarm
  extension                  k per configuration: median 12.0, 9 to 15, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

== Detection: forest, plain, own two rows (detected/runs, median delay and range, forests: median over configurations [range]) ==
| group | conventional | reliability alone | extension |
|---|---|---|---|
| broker-unavailable | L1 | 12.0/12 [12-12] (10.0 s) | 12.0/12 [12-12] (10.5 s) | 12.0/12 [12-12] (9.2 s) |
| content-db-lock | L1 | 12.0/12 [11-12] (37.3 s) | 12.0/12 [12-12] (12.6 s) | 12.0/12 [12-12] (12.6 s) |
| media-pod-replacement | L1 | 11.0/12 [11-11] (10.4 s) | 0.0/12 [0-0] | 11.0/12 [11-11] (10.4 s) |
| content-media-packet-drop | L1 | 11.0/12 [11-12] (5.0 s) | 0.0/12 [0-0] | 11.0/12 [11-12] (5.0 s) |
| held-reply | L1 | 6.5/12 [2-8] (9.0 s) | 12.0/12 [12-12] (20.8 s) | 12.0/12 [11-12] (16.2 s) |
| single-lost-reply | L1 | 12.0/12 [9-12] (13.6 s) | 8.0/12 [4-12] (46.8 s) | 12.0/12 [10-12] (13.6 s) |
| held-outcome | L1 | 8.0/12 [2-10] (8.5 s) | 12.0/12 [12-12] (21.4 s) | 11.0/12 [10-12] (15.5 s) |
| single-lost-outcome | L1 | 9.5/12 [3-11] (17.4 s) | 0.0/12 [0-0] | 9.5/12 [3-11] (17.4 s) |
| consumer-held-request | L1 | 10.0/12 [9-10] (11.3 s) | 1.0/12 [1-3] (42.7 s) | 10.0/12 [9-10] (11.3 s) |
| malformed-message | L1 | 8.0/12 [5-12] (16.8 s) | 12.0/12 [12-12] (18.6 s) | 12.0/12 [12-12] (17.7 s) |
| component-level | L1 | 46.0/48 [45-47] (10.5 s) | 24.0/48 [24-24] (11.3 s) | 46.0/48 [46-47] (10.1 s) |
| item-level | L1 | 53.5/72 [36-60] (13.1 s) | 45.0/72 [41-51] (21.2 s) | 66.0/72 [58-67] (15.0 s) |
| item-level without the malformed message | L1 | 46.0/60 [27-49] (12.8 s) | 33.0/60 [29-39] (22.9 s) | 54.0/60 [46-55] (14.1 s) |
| four outbox item faults | L1 | 36.0/48 [18-39] (13.6 s) | 32.0/48 [28-36] (22.8 s) | 44.0/48 [37-45] (15.3 s) |
| broker-unavailable | L2 | 12.0/12 [12-12] (13.0 s) | 12.0/12 [12-12] (9.3 s) | 12.0/12 [12-12] (9.3 s) |
| content-db-lock | L2 | 12.0/12 [12-12] (31.8 s) | 12.0/12 [12-12] (13.2 s) | 12.0/12 [12-12] (13.2 s) |
| media-pod-replacement | L2 | 12.0/12 [12-12] (10.7 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (10.7 s) |
| content-media-packet-drop | L2 | 12.0/12 [12-12] (8.0 s) | 0.0/12 [0-0] | 12.0/12 [12-12] (8.0 s) |
| held-reply | L2 | 2.0/12 [2-3] (12.5 s) | 12.0/12 [12-12] (18.0 s) | 12.0/12 [12-12] (18.0 s) |
| single-lost-reply | L2 | 8.0/12 [5-10] (14.3 s) | 12.0/12 [12-12] (35.8 s) | 12.0/12 [12-12] (19.1 s) |
| held-outcome | L2 | 0.5/12 [0-2] (42.6 s) | 12.0/12 [12-12] (20.9 s) | 12.0/12 [12-12] (20.9 s) |
| single-lost-outcome | L2 | 7.0/12 [5-9] (18.9 s) | 0.0/12 [0-0] | 7.0/12 [5-9] (18.9 s) |
| consumer-held-request | L2 | 7.0/12 [5-8] (13.4 s) | 11.0/12 [9-12] (32.3 s) | 12.0/12 [11-12] (17.3 s) |
| malformed-message | L2 | 5.0/12 [1-11] (17.1 s) | 12.0/12 [12-12] (17.5 s) | 12.0/12 [12-12] (17.5 s) |
| component-level | L2 | 48.0/48 [48-48] (12.4 s) | 24.0/48 [24-24] (10.7 s) | 48.0/48 [48-48] (10.3 s) |
| item-level | L2 | 29.0/72 [25-36] (16.4 s) | 59.0/72 [57-60] (21.3 s) | 67.0/72 [65-69] (18.5 s) |
| item-level without the malformed message | L2 | 24.0/60 [20-30] (15.2 s) | 47.0/60 [45-48] (24.2 s) | 55.0/60 [53-57] (18.9 s) |
| four outbox item faults | L2 | 17.5/48 [14-22] (16.0 s) | 36.0/48 [36-36] (21.7 s) | 43.0/48 [41-45] (19.0 s) |
| broker-unavailable | both loads | 24.0/24 [24-24] (10.8 s) | 24.0/24 [24-24] (9.7 s) | 24.0/24 [24-24] (9.2 s) |
| content-db-lock | both loads | 24.0/24 [23-24] (33.1 s) | 24.0/24 [24-24] (12.8 s) | 24.0/24 [24-24] (12.8 s) |
| media-pod-replacement | both loads | 23.0/24 [23-23] (10.5 s) | 0.0/24 [0-0] | 23.0/24 [23-23] (10.5 s) |
| content-media-packet-drop | both loads | 23.0/24 [23-24] (5.5 s) | 0.0/24 [0-0] | 23.0/24 [23-24] (5.5 s) |
| held-reply | both loads | 9.0/24 [4-10] (9.0 s) | 24.0/24 [24-24] (18.7 s) | 24.0/24 [23-24] (17.1 s) |
| single-lost-reply | both loads | 19.5/24 [17-22] (13.6 s) | 20.0/24 [16-24] (40.3 s) | 24.0/24 [22-24] (15.0 s) |
| held-outcome | both loads | 8.5/24 [3-11] (8.8 s) | 24.0/24 [24-24] (21.1 s) | 23.0/24 [22-24] (19.8 s) |
| single-lost-outcome | both loads | 16.0/24 [8-20] (17.5 s) | 0.0/24 [0-0] | 16.0/24 [8-20] (17.5 s) |
| consumer-held-request | both loads | 16.0/24 [15-18] (12.5 s) | 12.0/24 [10-14] (32.3 s) | 22.0/24 [20-22] (13.4 s) |
| malformed-message | both loads | 14.0/24 [8-18] (16.9 s) | 24.0/24 [24-24] (18.1 s) | 24.0/24 [24-24] (17.5 s) |
| component-level | both loads | 94.0/96 [93-95] (11.3 s) | 48.0/96 [48-48] (10.8 s) | 94.0/96 [94-95] (10.4 s) |
| item-level | both loads | 83.0/144 [66-96] (14.3 s) | 104.0/144 [98-110] (21.2 s) | 132.5/144 [124-136] (16.9 s) |
| item-level without the malformed message | both loads | 68.5/120 [50-78] (13.4 s) | 80.0/120 [74-86] (23.2 s) | 108.5/120 [100-112] (16.7 s) |
| four outbox item faults | both loads | 52.5/96 [35-61] (14.9 s) | 68.0/96 [64-72] (22.4 s) | 87.0/96 [79-90] (17.0 s) |

False alarms, all loads, all fault-free time:
  conventional               k per configuration: median 9.0, 6 to 12, 20 of 20 configurations with an alarm
  reliability alone          k per configuration: median 1.0, 0 to 2, 14 of 20 configurations with an alarm
  extension                  k per configuration: median 10.0, 7 to 13, 20 of 20 configurations with an alarm
Bursts with an alarm, both loads: conventional 13.5 of 24, reliability alone 0.0 of 24, extension 13.5 of 24, conventional against reliability alone: 0.00048828125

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
  item-level without the malformed message: added from t0 only 44, before the onset only 0, p = 1.1368683772161603e-13
== Chance reference: forest, plain ==
  component-level: added from t0 only 0, before the onset only 0, p = no test
  item-level: added from t0 only 45, before the onset only 0, p = 5.684341886080802e-14
  item-level without the malformed message: added from t0 only 37, before the onset only 0, p = 1.4551915228366852e-11
Holm over the four tests: thresholds, component-level: p no test, adjusted None / thresholds, item-level: p 2.524354896707238e-29, adjusted 1.0097419586828951e-28 / forest, two-largest, component-level: p no test, adjusted None / forest, two-largest, item-level: p 4.440892098500626e-16, adjusted 1.3322676295501878e-15

Classifier conventional | 30 s                                        macro-F1 L1 0.795 (0.781-0.817), L2 0.741 (0.732-0.761)
Classifier conventional | 60 s                                        macro-F1 L1 0.783 (0.774-0.791), L2 0.731 (0.721-0.743)
Classifier conventional | 60 s | burst class                          macro-F1 L1 0.767 (0.755-0.780), L2 0.742 (0.715-0.753)
Classifier conventional | 60 s | zero fill                            macro-F1 L1 0.783 (0.774-0.791), L2 0.731 (0.721-0.743)
Classifier conventional, single target (variant) | 60 s      macro-F1 L1 0.780 (0.769-0.791), L2 0.742 (0.718-0.756)
Classifier extension | 30 s                                           macro-F1 L1 0.989 (0.985-0.992), L2 0.986 (0.977-0.992)
Classifier extension | 60 s                                           macro-F1 L1 0.998 (0.992-1.000), L2 0.998 (0.992-1.000)
Classifier extension | 60 s | burst class                             macro-F1 L1 0.996 (0.996-0.996), L2 0.992 (0.992-0.992)
Classifier extension | 60 s | zero fill                               macro-F1 L1 0.998 (0.992-1.000), L2 0.998 (0.992-1.000)
Classifier reliability alone | 30 s                                   macro-F1 L1 0.801 (0.782-0.809), L2 0.849 (0.833-0.862)
Classifier reliability alone | 60 s                                   macro-F1 L1 0.893 (0.880-0.901), L2 0.941 (0.932-0.947)
Classifier reliability alone | 60 s | burst class                     macro-F1 L1 0.889 (0.881-0.905), L2 0.929 (0.926-0.934)
Classifier reliability alone | 60 s | zero fill                       macro-F1 L1 0.893 (0.880-0.901), L2 0.941 (0.932-0.947)
Detect, then classify, conventional       macro-F1 over eleven: L1 0.512, L2 0.536, over the ten faults: L1 0.534, L2 0.558
Detect, then classify, reliability alone  macro-F1 over eleven: L1 0.773, L2 0.745, over the ten faults: L1 0.800, L2 0.770
Detect, then classify, extension          macro-F1 over eleven: L1 0.915, L2 0.936, over the ten faults: L1 0.935, L2 0.950
