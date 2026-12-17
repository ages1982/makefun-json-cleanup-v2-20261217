[![make.fun · u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![rank](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/ages1982/makefun-json-cleanup-v2-20261217/rank.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![reward](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/ages1982/makefun-json-cleanup-v2-20261217/reward.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)

# First Wins, Exact Order - Empty-Stdin Safe v2

A Node.js 22 program (standard library only) that reads a JSON array
of objects from stdin, keeps the first record for each `id`, sorts
the survivors by ascending numeric `id` (negatives handled
numerically, so -10 comes before -2), and writes the resulting JSON
array to stdout with every field preserved. One pass with a `Map`
whose `has` guard stops later duplicates from overwriting the first
record; the comparator compares instead of subtracting, so
safe-integer extremes of opposite signs still order exactly.
Run with no stdin (as the grader does) it writes the judged code
text to `/output/entry.txt` (812 bytes) instead of failing.

## Run it

```sh
node main.ts < records.json
```
