# Fatigue in Tennis: Rest Barely Matters, a Three-Set Win Does

Published 2026-07-28, numbers last re-run 2026-10-09. Full study with method, references and limitations: <https://deucewire.com/lab/does-fatigue-matter-in-tennis-209000-matches>

## Finding

Across 209,000 ATP and WTA matches since 2023, the rested player beats one who played yesterday just 52.9% of the time. A three-set win the day before costs about 4.5 points net of opponent quality, on hard and clay alike. Our later 218,890-match study refines this into a gradient in games played.

## How hard yesterday was

| Yesterday's match | Win rate today |
| --- | --- |
| Won in straight sets | 51.6% |
| Survived a three-setter | 44.7% |

Data: [`table_1.csv`](table_1.csv)

## Controlling for player quality

| Surface | Extra-set fatigue cost |
| --- | --- |
| Hard | −4.4 points |
| Clay | −4.6 points |

Data: [`table_2.csv`](table_2.csv)

## Against the market

| Yesterday's match | Won next day | Implied by odds |
| --- | --- | --- |
| Won in straight sets | 51.2% | 51.0% |
| Survived a three-setter | 45.2% | 46.2% |

Data: [`table_3.csv`](table_3.csv)

## Questions

**Does the fatigue effect make money if you bet it?**

Not on its own. On the roughly 20,000 matches where we have odds, straight-set winners won 51.2% the next day against 51.0% implied by the price, and three-set-war winners won 45.2% against 46.2% implied. The market already prices the hangover. Its real use is defensive: it tells you when the 'he's tired' angle is already in the number, so you don't overpay for it.

**Isn't the drop just because three-set winners face a tougher next opponent?**

Partly, and that was the biggest confound to remove. Restricting to players who won yesterday puts both groups in the same round, and scoring each match against its rating-expected win probability nets out opponent strength directly. That cuts the raw seven-point gap to about four or five points, but it doesn't disappear. Tougher next opponents explain roughly a third of the raw number. The rest looks like fatigue.

## Use and citation

Figures and tables are licensed CC BY 4.0. Cite as: DeuceWire Lab, "Fatigue in Tennis: Rest Barely Matters, a Three-Set Win Does", 2026-10-09, https://deucewire.com/lab/does-fatigue-matter-in-tennis-209000-matches
