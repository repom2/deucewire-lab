# First-Serve Percentage Barely Predicts Who Wins a Tennis Match

Published 2026-08-07, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/first-serve-percentage-overrated-13500-matches>

## Finding

Across 14,082 ATP and WTA matches, the player who landed more of their first serves won 55.9% of the time, barely better than a coin flip. The player who won more points behind their first serve won 84.9% of the time. Broadcasts show the first number; the second is the one that predicts the result.

## Table 1

| The player who had the higher… | won the match |
| --- | --- |
| First-serve percentage (serves landed) | 55.9% |
| First-serve points won | 84.9% |

Data: [`table_1.csv`](table_1.csv)

## Large gaps

| Gap between the players | Higher first-serve % wins | Higher first-serve points won wins |
| --- | --- | --- |
| 0 to 2 points | 49.6% | 53.5% |
| 2 to 5 points | 52.7% | 65.9% |
| 5 to 10 points | 54.4% | 82.4% |
| 10 to 20 points | 59.4% | 95.0% |
| Over 20 points | 66.9% | 99.3% |

Data: [`table_2.csv`](table_2.csv)

## Why first-serve percentage is weak

| First serves landed | WTA: first-serve points won | ATP: first-serve points won |
| --- | --- | --- |
| Under 55% | 64.6% | 69.8% |
| 55 to 60% | 63.9% | 69.7% |
| 60 to 65% | 63.0% | 69.6% |
| 65 to 70% | 61.5% | 68.9% |
| Over 70% | 60.2% | 65.4% |

Data: [`table_3.csv`](table_3.csv)

## Why first-serve percentage is weak

| First serves landed | WTA: FS points won | WTA: match win | ATP: FS points won | ATP: match win |
| --- | --- | --- | --- | --- |
| 50 to 55% | 64.9% | 46.3% | 69.7% | 44.1% |
| 45 to 50% | 63.5% | 36.5% | 69.8% | 41.5% |
| 40 to 45% | 65.6% | 33.3% | 70.2% | 39.7% |
| Under 40% | 65.4% | 31.0% | 71.1% | 41.4% |

Data: [`table_4.csv`](table_4.csv)

## Questions

**Doesn't a higher first-serve percentage obviously help?**

It helps a little. Comparing the two players inside the same match, the one who landed a higher share of first serves won 55.9% of the time. The problem is what it costs: players who landed over 70% of first serves won only 60.2% of those points in the WTA, against 64.6% for players landing under 55%, and the ATP shows the same slide, 65.4% against 69.8%. You buy consistency with effectiveness, so the number rises while the serve gets weaker. That is why it barely predicts anything.

**Is second serve more important in women's tennis?**

No, and we expected the opposite. The player who won more second-serve points took the match 77.9% of the time in the WTA and 77.1% in the ATP. Service points overall are just as symmetric: winning that battle takes the match 94.7% of the time in the WTA and 92.2% in the ATP. An earlier version of this article claimed a large tour split there; that was a computation error on our side and is corrected in the method note.

**Why only 2026 matches?**

Our match database goes back further, but per-match serve splits only arrive in the feed from 2026 onward. Everything in this article is restricted to matches where both players have complete first and second serve statistics, which is 14,082 matches. We would rather report a smaller honest sample than pad it with matches where the serve numbers are missing.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "First-Serve Percentage Barely Predicts Who Wins a Tennis Match", 2026-10-09, https://deucewire.com/lab/first-serve-percentage-overrated-13500-matches
