# S10. Alarm signals and their limits

The alarm signals of the two telemetry sets and, for each, the limit used by the threshold rules in each of the 24 fits (two workloads, twelve folds of leave-one-block-out). Every value is read from the stored records of the scoring program. Nothing here was computed anew, and nothing changes a result.

The limit of a signal comes from the fault-free runs of the eleven training blocks at the same workload. The column "kind" names the rule the scoring program applied, and the two ranges give the largest fault-free value and the limit over the 24 fits.

## Conventional telemetry (25 alarm signals)

| Signal | Kind | Largest fault-free value | Limit |
|---|---|---|---|
| target down (0/1) | event | 0 | 0 |
| queue depth (max) | count | 1 | 2 |
| request failures | event | 0 | 0 |
| retries | event | 0 | 0 |
| dead letters | event | 0 | 0 |
| outbox publish failures | event | 0 | 0 |
| consumed: media validation surge | event | 9 to 13 | 9 to 15 |
| consumed: saga events surge | event | 18 to 26 | 18 to 30 |
| consumed: content outcomes surge | event | 10 to 13 | 10 to 15 |
| consumed: content compensation surge | event | 0 | 0 |
| handler duration: media validation (s) | age | 0.01088 to 0.02295 | 5.011 to 5.023 |
| handler duration: saga events (s) | age | 0.008776 to 0.01798 | 5.009 to 5.018 |
| handler duration: content outcomes (s) | age | 0.0101 to 0.0135 | 5.01 to 5.014 |
| flow balance: requests succeeded -> published by content drought | ratio | 0.4762 to 0.75 | 0.6071 to 0.8125 |
| flow balance: published by content -> consumed: media validation drought | ratio | 0.6657 to 1 | 0.7493 to 1 |
| flow balance: consumed: media validation -> published by media drought | ratio | 0.6667 | 0.75 |
| flow balance: published by media -> consumed: saga events drought | ratio | 0.5 to 0.8 | 0.625 to 0.85 |
| flow balance: consumed: saga events -> published by saga drought | ratio | 0.5 to 0.6667 | 0.625 to 0.75 |
| flow balance: published by saga -> consumed: content outcomes drought | ratio | 0.6676 to 1 | 0.7507 to 1 |
| flow balance: requests succeeded -> consumed: content outcomes drought | ratio | 0.6667 to 0.75 | 0.75 to 0.8125 |
| request duration (s) | age | 0.01186 to 0.08068 | 5.012 to 5.081 |
| sustained queue depth | sustained | 0 | 0 |
| node processor use: node a | ratio | 0.1865 to 0.2146 | 0.3899 to 0.4109 |
| node processor use: node b | ratio | 0.06759 to 0.08327 | 0.3007 to 0.3125 |
| node processor use: node c | ratio | 0.05312 to 0.05806 | 0.2898 to 0.2935 |

## Reliability telemetry (22 alarm signals)

| Signal | Kind | Largest fault-free value | Limit |
|---|---|---|---|
| content outbox oldest age (s) | age | 1.017 to 1.06 | 6.017 to 6.06 |
| media outbox oldest age (s) | age | 0.9326 to 0.9838 | 5.933 to 5.984 |
| saga outbox oldest age (s) | age | 0.9893 to 1.005 | 5.989 to 6.005 |
| saga oldest open age (s) | age | 0.8919 to 1.006 | 5.892 to 6.006 |
| editorial publishing oldest age (s) | age | 2.529 to 2.96 | 7.529 to 7.96 |
| canary oldest outstanding age (s) | age | 2.385 to 2.681 | 7.385 to 7.925 |
| write probe last success age (s) | age | 4.133 to 5.001 | 10.99 to 18.94 |
| event age: media validation (s) | age | 1.049 to 1.072 | 6.24 to 6.573 |
| event age: saga events (s) | age | 0.9357 to 1.072 | 6.238 to 6.385 |
| event age: content outcomes (s) | age | 1.031 to 1.053 | 7.815 to 8.065 |
| outbox redispatches | event | 0 | 0 |
| inbox duplicates | event | 0 | 0 |
| canaries lost | event | 0 | 0 |
| inbox quarantined (malformed) | event | 0 | 0 |
| outbox head-of-line skips | event | 0 | 0 |
| saga compensations | event | 0 | 0 |
| saga compensation pending | event | 0 | 0 |
| write probe failures | event | 0 | 0 |
| saga deadline overruns | event | 0 | 0 |
| content outbox deadline overruns | event | 0 | 0 |
| media outbox deadline overruns | event | 0 | 0 |
| saga outbox deadline overruns | event | 0 | 0 |

## Flow balances with a limit of 1

A flow balance is a ratio, so its limit cannot exceed 1. Where the largest fault-free value of a flow balance is 1, its limit is 1 and the balance cannot flag in that fit under the primary rule. Fits in which this holds, of the twelve per workload:

| Flow balance | L1 | L2 |
|---|---|---|
| requests succeeded -> published by content drought | 0 of 12 | 0 of 12 |
| published by content -> consumed: media validation drought | 0 of 12 | 11 of 12 |
| consumed: media validation -> published by media drought | 0 of 12 | 0 of 12 |
| published by media -> consumed: saga events drought | 0 of 12 | 0 of 12 |
| consumed: saga events -> published by saga drought | 0 of 12 | 0 of 12 |
| published by saga -> consumed: content outcomes drought | 11 of 12 | 0 of 12 |
| requests succeeded -> consumed: content outcomes drought | 0 of 12 | 0 of 12 |

2 of the 7 flow balances reach a limit of 1 in at least one fit. The flow balance variant in S0, S1 and S5 lets such a balance flag on a complete shortfall in two consecutive rows.

## Processor use per node

The primary rule sets the limit of processor use per node to the largest fault-free value plus a quarter of the distance from that value to full use: limit = maximum + 0.25 x (1 - maximum). The table gives both for every fit, as fractions of full use. The narrower variant reported in the paper uses the general rule for a signal without this addition.

| Workload | Fold | Node | Largest fault-free value | Limit |
|---|---|---|---|---|
| L1 | 1 | a | 0.1915 | 0.3937 |
| L1 | 2 | a | 0.1915 | 0.3937 |
| L1 | 3 | a | 0.1915 | 0.3937 |
| L1 | 4 | a | 0.1915 | 0.3937 |
| L1 | 5 | a | 0.1915 | 0.3937 |
| L1 | 6 | a | 0.1915 | 0.3937 |
| L1 | 7 | a | 0.1915 | 0.3937 |
| L1 | 8 | a | 0.1865 | 0.3899 |
| L1 | 9 | a | 0.1915 | 0.3937 |
| L1 | 10 | a | 0.1915 | 0.3937 |
| L1 | 11 | a | 0.1915 | 0.3937 |
| L1 | 12 | a | 0.1915 | 0.3937 |
| L2 | 1 | a | 0.2146 | 0.4109 |
| L2 | 2 | a | 0.2146 | 0.4109 |
| L2 | 3 | a | 0.2146 | 0.4109 |
| L2 | 4 | a | 0.2146 | 0.4109 |
| L2 | 5 | a | 0.2146 | 0.4109 |
| L2 | 6 | a | 0.2146 | 0.4109 |
| L2 | 7 | a | 0.2146 | 0.4109 |
| L2 | 8 | a | 0.2146 | 0.4109 |
| L2 | 9 | a | 0.2146 | 0.4109 |
| L2 | 10 | a | 0.2146 | 0.4109 |
| L2 | 11 | a | 0.1889 | 0.3917 |
| L2 | 12 | a | 0.2146 | 0.4109 |
| L1 | 1 | b | 0.0737 | 0.3052 |
| L1 | 2 | b | 0.0737 | 0.3052 |
| L1 | 3 | b | 0.0737 | 0.3052 |
| L1 | 4 | b | 0.0737 | 0.3052 |
| L1 | 5 | b | 0.0737 | 0.3052 |
| L1 | 6 | b | 0.0737 | 0.3052 |
| L1 | 7 | b | 0.0737 | 0.3052 |
| L1 | 8 | b | 0.0737 | 0.3052 |
| L1 | 9 | b | 0.0737 | 0.3052 |
| L1 | 10 | b | 0.0737 | 0.3052 |
| L1 | 11 | b | 0.0737 | 0.3052 |
| L1 | 12 | b | 0.0676 | 0.3007 |
| L2 | 1 | b | 0.0833 | 0.3125 |
| L2 | 2 | b | 0.0826 | 0.3120 |
| L2 | 3 | b | 0.0833 | 0.3125 |
| L2 | 4 | b | 0.0833 | 0.3125 |
| L2 | 5 | b | 0.0833 | 0.3125 |
| L2 | 6 | b | 0.0833 | 0.3125 |
| L2 | 7 | b | 0.0833 | 0.3125 |
| L2 | 8 | b | 0.0833 | 0.3125 |
| L2 | 9 | b | 0.0833 | 0.3125 |
| L2 | 10 | b | 0.0833 | 0.3125 |
| L2 | 11 | b | 0.0833 | 0.3125 |
| L2 | 12 | b | 0.0833 | 0.3125 |
| L1 | 1 | c | 0.0550 | 0.2912 |
| L1 | 2 | c | 0.0550 | 0.2912 |
| L1 | 3 | c | 0.0550 | 0.2912 |
| L1 | 4 | c | 0.0550 | 0.2912 |
| L1 | 5 | c | 0.0550 | 0.2912 |
| L1 | 6 | c | 0.0550 | 0.2912 |
| L1 | 7 | c | 0.0550 | 0.2912 |
| L1 | 8 | c | 0.0550 | 0.2912 |
| L1 | 9 | c | 0.0531 | 0.2898 |
| L1 | 10 | c | 0.0550 | 0.2912 |
| L1 | 11 | c | 0.0550 | 0.2912 |
| L1 | 12 | c | 0.0550 | 0.2912 |
| L2 | 1 | c | 0.0581 | 0.2935 |
| L2 | 2 | c | 0.0581 | 0.2935 |
| L2 | 3 | c | 0.0561 | 0.2921 |
| L2 | 4 | c | 0.0581 | 0.2935 |
| L2 | 5 | c | 0.0581 | 0.2935 |
| L2 | 6 | c | 0.0581 | 0.2935 |
| L2 | 7 | c | 0.0581 | 0.2935 |
| L2 | 8 | c | 0.0581 | 0.2935 |
| L2 | 9 | c | 0.0581 | 0.2935 |
| L2 | 10 | c | 0.0581 | 0.2935 |
| L2 | 11 | c | 0.0581 | 0.2935 |
| L2 | 12 | c | 0.0581 | 0.2935 |

Over the 72 values the largest fault-free value lies between 0.053 and 0.215 and the limit between 0.290 and 0.411. The identity above holds for each of them.

## The dated rules

The rules of the analysis were written down in a file dated 3 December 2026, before the campaign. That file is kept by the author and is not part of this supplement. Its SHA-256 is `8edb3f26cac9cf35c078bff7c2abed6188dfc8df830aa7584e454295b88ef170`, so that a copy shown later can be compared with it. The hashes of the program files that hold the signal lists and the rules are in the machine-readable reports S6 and S7 under "programs".
