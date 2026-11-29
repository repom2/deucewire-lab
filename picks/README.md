# DeuceWire pick record

Every bet the DeuceWire model has placed under its current rules, in one file: [`picks.csv`](picks.csv). The file is refreshed from <https://deucewire.com/picks.csv> once a day.

When this page was written (2026-11-29) the file held 131 bets from 2026-10-17: 54 won, 67 lost, 3 push, 6 void, 1 not played yet. That is 54 wins from 121 settled bets.

The model stakes real money, and every bet was published before its match started. Losses are in the file. A bet that has not been revealed on the site yet is not in it either.

Returns depend on stake size and on commission, so they are not summed here. The graded record with return on stakes and closing-line value is at <https://deucewire.com/bot>.

## Columns

| Column | Meaning |
| --- | --- |
| `date` | Day the match was played (or is scheduled). |
| `tournament` | Tournament name. |
| `match` | The two players. |
| `pick` | What was bet: a player to win or a game handicap. |
| `odds` | Decimal odds taken when the bet was placed. |
| `units` | Stake in units. One unit is 1% of the bankroll. |
| `result` | won, lost, push, void, or pending. Void means the match was cancelled. |
| `rules` | current: the model's main rule set. side lane: a rule set run alongside it. |
| `venue` | Where the price was taken. |
| `closing_price` | beat or did not beat: whether the bet's price was better than the fair closing price. Empty when not measured. |
| `score` | Final score, once played. |
| `reasoning` | The short reasoning published with the pick. |
| `page` | The page on the site that shows this pick. |

## Use and citation

Licensed CC BY 4.0. Cite as: DeuceWire pick record, https://deucewire.com/picks
