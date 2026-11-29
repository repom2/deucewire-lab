# Tennis Fatigue Is a Gradient in Games Played, Not a Marathon Cliff

Published 2026-08-12, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/no-marathon-cliff-tennis-fatigue-gradient-218000-matches>

## Finding

Across 218,890 player-matches, next-day fatigue is a smooth gradient in the total games of the previous win, from a +3.4 point bonus after an easy win of 16 games or fewer to a -4.4 point penalty after 31 or more, on one day of rest. Our flat -4.5 point three-set rule was wrong in both directions.

## Result: a gradient in games, moderated by rest

| Games in the previous win | 1 day rest | 2 days | 3+ days |
| --- | --- | --- | --- |
| 16 or fewer | +3.42 (n=31,798) | +2.13 | +2.33 |
| 17-19 | +1.11 | +0.35 | −0.46 |
| 20-22 | −0.48 | +0.24 | −1.38 |
| 23-26 | −2.12 | −0.93 | −2.52 |
| 27-30 | −2.59 | −1.22 | −3.01 |
| 31 or more | −4.36 (n=15,445) | −2.36 | +1.46 |

Data: [`table_1.csv`](table_1.csv)

## No marathon cliff

| Previous win, deciding set | Residual |
| --- | --- |
| Reached 6-6 (tiebreak or extended set) | −3.60pp |
| Ended 12 games (7-5) | −3.68pp |

Data: [`table_2.csv`](table_2.csv)

## Rest moderates the effect

| Rest before the next match | Fatigue slope |
| --- | --- |
| 1 day | −0.411 pp per extra game |
| 2 days | −0.226 pp per extra game |
| 3 or more days | −0.118 pp per extra game (not significant) |

Data: [`table_3.csv`](table_3.csv)

## Questions

**Is there a marathon hangover effect in tennis?**

There is a hangover, but it is a smooth gradient, not a cliff. The more games a player needed to win their previous match, the worse they perform against rating expectation, from +3.42 percentage points after a win of 16 games or fewer to -4.36 after 31 or more on one day of rest. A deciding set that reached 6-6 (-3.60pp) costs the same as one that ended 7-5 (-3.68pp), so the marathon flag adds nothing once total games are counted.

**How much does a three-set win the day before really cost?**

The honest three-set versus two-set gap on 218,890 player-matches is -3.36 percentage points against ELO expectation, not the flat -4.5 we published earlier. And an easy win is not neutral: winning in 16 games or fewer the day before comes with a +3.4 point bonus, the largest single cell in the study (n=31,798), which a flat penalty rule scores as zero.

**Is the fatigue gradient physical or just a form signal?**

The rest decay is the evidence it is physical: the slope is -0.411 percentage points per extra game at one day of rest, -0.226 at two days, and a non-significant -0.118 at three or more. A pure form signal would not care how many days pass before the next match; this one roughly halves per extra rest day, which looks like recovery. It is evidence rather than proof, because our data has no match-duration column and total games also encodes how comfortably the player won.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "Tennis Fatigue Is a Gradient in Games Played, Not a Marathon Cliff", 2026-10-09, https://deucewire.com/lab/no-marathon-cliff-tennis-fatigue-gradient-218000-matches
