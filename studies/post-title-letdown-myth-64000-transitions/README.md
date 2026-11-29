# The Post-Title Dip in Tennis Is Rating Overshoot, Not a Letdown

Published 2026-08-12, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/post-title-letdown-myth-64000-transitions>

## Finding

Across 64,669 ATP and WTA event transitions from 2018 to 2026, a player who just won a title underperforms our pooled ELO by 3.5 percentage points in their next first match. The letdown story is still wrong: runners-up dip just as much, and the deficit vanishes on a pure surface rating book. The mechanism is rating overshoot.

## Result

| Prior event | n | Residual vs ELO | z |
| --- | --- | --- | --- |
| Won the title | 1,922 | −3.5pp | −3.44 |
| Lost the final | 1,924 | −2.9pp | −2.73 |
| Lost the semi-final | 3,804 | −1.5pp | −2.00 |
| Lost the quarter-final | 7,412 | +0.1pp | +0.11 |
| Lost their opening match | 31,223 | +0.3pp | +0.77 |

Data: [`table_1.csv`](table_1.csv)

## Test 1: winner and runner-up

| Same final, same week | n | Residual | z |
| --- | --- | --- | --- |
| Played five matches, won the title | 1,595 | −3.7pp | −3.33 |
| Played five matches, lost the final | 1,614 | −3.4pp | −2.95 |

Data: [`table_2.csv`](table_2.csv)

## Test 3: symmetric mean reversion

| ELO the prior event added | n | Residual | z |
| --- | --- | --- | --- |
| Lost 20+ | 8,399 | +1.3pp | +2.33 |
| Flat (−20 to +10) | 34,118 | −0.2pp | −0.43 |
| Gained 10 to 40 | 14,354 | +0.2pp | +0.34 |
| Gained 40 to 70 | 5,004 | −0.7pp | −1.04 |
| Gained 70+ | 2,794 | −2.3pp | −2.58 |

Data: [`table_3.csv`](table_3.csv)

## Test 4: timing

| Gap after winning a title | n | Residual | z |
| --- | --- | --- | --- |
| 0 to 7 days | 1,087 | −2.7pp | −1.99 |
| 8 to 14 days | 355 | +0.1pp | +0.03 |
| 15 to 21 days | 153 | −4.7pp | −1.37 |
| 22+ days | 327 | −8.8pp | −3.68 |

Data: [`table_4.csv`](table_4.csv)

## Questions

**Is the post-title letdown real in tennis?**

There is a real deficit: players who just won a title win their next match 3.5 percentage points less often than their own rating predicts, on 1,922 title transitions. But it is not psychological. Runners-up from the same finals dip just as much (−3.4pp vs −3.7pp for champions), and on a pure surface rating book the deficit disappears entirely. The rating overshot the hot week; the player is fine.

**Is the dip after winning a title just fatigue from a long week?**

No. If it were fatigue, the worst case would be the quickest turnaround. It is the opposite: playing again within 7 days of a title costs −2.7pp, while returning after 22 or more days costs −8.8pp, the worst timing cell in the study. Tired legs recover with rest; an inflated rating just sits there until results correct it.

**Can you bet on the post-title letdown?**

We have not shown that, and we are not claiming it. On the 174 title transitions from 2026 with de-vigged closing odds, players came in at +1.0pp against the market, which at that sample size means nothing. This is a model calibration finding: correct your own rating if it pools surfaces, but do not treat the letdown as a market edge. Our framework may use the correction to shade a price, never as the reason a bet exists.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "The Post-Title Dip in Tennis Is Rating Overshoot, Not a Letdown", 2026-10-09, https://deucewire.com/lab/post-title-letdown-myth-64000-transitions
