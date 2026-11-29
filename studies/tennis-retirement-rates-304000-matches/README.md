# One in 28 Tennis Matches Ends in a Retirement

Published 2026-08-14, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/tennis-retirement-rates-304000-matches>

## Finding

On 299,508 matches, 3.59% end in a retirement, climbing from 2.57% at ATP level to 4.09% at men's ITF level, with grass the safest surface. The strongest predictor is a prior retirement, a confound-stratified 2.24x odds ratio that our framework uses only as a brake, never as an edge.

## Base rates

| slice | matches | retirements | per match | per 1000 games |
| --- | --- | --- | --- | --- |
| ALL | 299,508 | 10,757 | 3.59% | 1.70 |
| ATP main tour | 24,109 | 620 | 2.57% | 1.06 |
| WTA main tour | 23,980 | 673 | 2.81% | 1.33 |
| Challenger (M) | 53,997 | 1,941 | 3.59% | 1.63 |
| ITF (M) | 94,604 | 3,870 | 4.09% | 1.96 |
| ITF (W) | 93,450 | 3,343 | 3.58% | 1.78 |

Data: [`table_1.csv`](table_1.csv)

## Who retires

| predictor | cells | rate |
| --- | --- | --- |
| Age | under 21 → 33+ | 1.49% → 2.28%, monotone |
| Surface | grass vs hard vs clay | 1.11% vs 1.86% vs 1.79% |
| Tier | ATP tour vs ITF (M) | 1.29% vs 2.05% |
| Draw stage | finals vs earlier rounds | 1.46% vs 1.83–1.88% |
| Load | 100+ games in prior 7d vs fresh | 2.89% vs 1.60% |

Data: [`table_2.csv`](table_2.csv)

## Questions

**How often do professional tennis players retire mid-match?**

On 299,508 matches across ATP, WTA, Challenger and ITF levels, 3.59% ended in a retirement, about one match in 28, or 1.70 retirements per 1000 games. The rate climbs as you go down the ladder: 2.57% at ATP main-tour level but 4.09% at men's ITF level. Published sports-medicine studies of the middle tiers report 1.56 (men) and 1.36 (women) per 1000 games, right where our equivalent slices land.

**Which players are most likely to retire mid-match?**

The strongest predictor is having done it before: stratified by tier, age and career length, players with prior retirements carry a 2.24x odds ratio, replicated on both tours. Older players retire more (2.28% at 33+, 1.49% under 21), heavy recent load nearly doubles the rate (2.89% after 100+ games in seven days), and grass is the safest surface (1.11% vs 1.86% on hard).

**Do best-of-five matches cause more retirements?**

Davis Cup research found best-of-five format carrying more than five times the retirement risk. Our data cannot confirm or deny it: our detector infers retirements from scorelines, and a best-of-five retirement after two completed winner sets is invisible to it, so our Slam cells undercount. What we can say is that the naive pooled comparison, where best-of-five looks safer, is an artifact of tier and measurement, not evidence about the format.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "One in 28 Tennis Matches Ends in a Retirement", 2026-10-09, https://deucewire.com/lab/tennis-retirement-rates-304000-matches
