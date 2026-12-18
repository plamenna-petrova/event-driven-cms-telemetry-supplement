Correctly named runs, mean over the five seeds / runs (primary pass, leave-one-block-out)

## Random Forest at the true onset, 60 s

| category | load | conventional | reliability alone | extension |
|---|---|---|---|---|
| component-level | L1 | 48.0/48 | 41.0/48 | 48.0/48 |
| component-level | L2 | 46.8/48 | 42.2/48 | 48.0/48 |
| item-level | L1 | 44.0/72 | 71.2/72 | 71.8/72 |
| item-level | L2 | 40.6/72 | 72.0/72 | 71.8/72 |
| four outbox item faults | L1 | 20.0/48 | 47.2/48 | 47.8/48 |
| four outbox item faults | L2 | 16.6/48 | 48.0/48 | 47.8/48 |
| macro-F1, eleven classes | L1 / L2 | 0.783 / 0.731 | 0.893 / 0.941 | 0.998 / 0.998 |

| class | load | conventional | reliability alone | extension |
|---|---|---|---|---|
| fault-free | L1 | 12.0/12 | 5.6/12 | 12.0/12 |
| fault-free | L2 | 10.6/12 | 10.0/12 | 12.0/12 |
| broker-unavailable | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| broker-unavailable | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
| content-db-lock | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| content-db-lock | L2 | 11.0/12 | 12.0/12 | 12.0/12 |
| media-pod-replacement | L1 | 12.0/12 | 9.4/12 | 12.0/12 |
| media-pod-replacement | L2 | 12.0/12 | 9.8/12 | 12.0/12 |
| content-media-packet-drop | L1 | 12.0/12 | 7.6/12 | 12.0/12 |
| content-media-packet-drop | L2 | 11.8/12 | 8.4/12 | 12.0/12 |
| held-reply | L1 | 2.2/12 | 12.0/12 | 12.0/12 |
| held-reply | L2 | 8.4/12 | 12.0/12 | 12.0/12 |
| single-lost-reply | L1 | 8.0/12 | 12.0/12 | 12.0/12 |
| single-lost-reply | L2 | 4.6/12 | 12.0/12 | 12.0/12 |
| held-outcome | L1 | 3.0/12 | 11.2/12 | 11.8/12 |
| held-outcome | L2 | 0.6/12 | 12.0/12 | 12.0/12 |
| single-lost-outcome | L1 | 6.8/12 | 12.0/12 | 12.0/12 |
| single-lost-outcome | L2 | 3.0/12 | 12.0/12 | 11.8/12 |
| consumer-held-request | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| consumer-held-request | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
| malformed-message | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| malformed-message | L2 | 12.0/12 | 12.0/12 | 12.0/12 |

## Detect, then classify (45 s at the alarm)

| category | load | conventional | reliability alone | extension |
|---|---|---|---|---|
| component-level | L1 | 38.6/48 | 24.0/48 | 38.6/48 |
| component-level | L2 | 41.0/48 | 24.0/48 | 41.0/48 |
| item-level | L1 | 24.0/72 | 72.0/72 | 72.0/72 |
| item-level | L2 | 24.0/72 | 68.4/72 | 71.0/72 |
| four outbox item faults | L1 | 0.0/48 | 48.0/48 | 48.0/48 |
| four outbox item faults | L2 | 0.0/48 | 46.4/48 | 47.0/48 |
| macro-F1, eleven classes | L1 / L2 | 0.512 / 0.536 | 0.773 / 0.745 | 0.915 / 0.936 |

| class | load | conventional | reliability alone | extension |
|---|---|---|---|---|
| fault-free | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| fault-free | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
| broker-unavailable | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| broker-unavailable | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
| content-db-lock | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| content-db-lock | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
| media-pod-replacement | L1 | 2.6/12 | 0.0/12 | 2.6/12 |
| media-pod-replacement | L2 | 6.0/12 | 0.0/12 | 6.0/12 |
| content-media-packet-drop | L1 | 12.0/12 | 0.0/12 | 12.0/12 |
| content-media-packet-drop | L2 | 11.0/12 | 0.0/12 | 11.0/12 |
| held-reply | L1 | 0.0/12 | 12.0/12 | 12.0/12 |
| held-reply | L2 | 0.0/12 | 12.0/12 | 12.0/12 |
| single-lost-reply | L1 | 0.0/12 | 12.0/12 | 12.0/12 |
| single-lost-reply | L2 | 0.0/12 | 10.4/12 | 11.0/12 |
| held-outcome | L1 | 0.0/12 | 12.0/12 | 12.0/12 |
| held-outcome | L2 | 0.0/12 | 12.0/12 | 12.0/12 |
| single-lost-outcome | L1 | 0.0/12 | 12.0/12 | 12.0/12 |
| single-lost-outcome | L2 | 0.0/12 | 12.0/12 | 12.0/12 |
| consumer-held-request | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| consumer-held-request | L2 | 12.0/12 | 10.0/12 | 12.0/12 |
| malformed-message | L1 | 12.0/12 | 12.0/12 | 12.0/12 |
| malformed-message | L2 | 12.0/12 | 12.0/12 | 12.0/12 |
