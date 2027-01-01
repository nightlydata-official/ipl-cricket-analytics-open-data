
# IPL Cricket Analytics Open Data

Indian Premier League (IPL) cricket worked out from every ball since 2008: careers and seasons, batter against bowler, powerplay, middle and death overs, partnerships, grounds, toss, chases, league tables recomputed, what each player was worth in runs and in win chance, results with and without a player.

Last update: **2027-01-01** · last match counted: **2026-05-31** · 52 tables · 54,505 rows · **CC BY 4.0** · from [cricketnightly.com](https://cricketnightly.com/open-data?utm_source=github)

## Quick start

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/ipl-cricket-analytics-open-data/main/data/"
value = pd.read_csv(base + "player-value.csv")
value[value.season == 2026].sort_values("batting_runs_above_ordinary", ascending=False).head()
```

```python
from datasets import load_dataset
duels = load_dataset("nightlydata/ipl-cricket-analytics-open-data", "duels")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/ipl-cricket-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/ipl-cricket-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/ipl-cricket-analytics-open-data
- Live JSON: https://cricketnightly.com/api/open
- For AI assistants (MCP server): https://cricketnightly.com/mcp-docs
- Every column explained: `DATA_DICTIONARY.md`, or `datapackage.json` for machines

## Tables

| table | rows | what it holds |
|---|---|---|
| [`player-value`](data/player-value.csv) | 2,804 | Every player in every season: runs beyond an ordinary player on the same balls and win chance added, batting and bowling |
| [`batting-pairs-value`](data/batting-pairs-value.csv) | 120 | Batting pairs by runs added beyond an ordinary pair, last three seasons |
| [`with-and-without`](data/with-and-without.csv) | 59 | Each side's wins with and without its players, last three seasons |
| [`ground-factors`](data/ground-factors.csv) | 15 | Runs, sixes and wickets at each ground against an ordinary one (100), since 2022 |
| [`toss-by-season`](data/toss-by-season.csv) | 19 | Toss choice and results by season |
| [`teams`](data/teams.csv) | 15 | Every franchise, dissolved ones included: matches, wins, finals, titles, first and last season. |
| [`seasons`](data/seasons.csv) | 19 | Every season: champion, runner-up, matches, scoring rate, average first innings, sixes, hundreds. |
| [`standings`](data/standings.csv) | 166 | League tables of every season, recomputed: points, wins, no-results, net run rate. |
| [`matches`](data/matches.csv) | 1,243 | Every match: date, sides, ground, toss, totals, result, player of the match. |
| [`finals`](data/finals.csv) | 19 | Every final: sides, totals, margin, ground. |
| [`players`](data/players.csv) | 809 | Every player: names, seasons, matches, wins, number of franchises. |
| [`career-batting`](data/career-batting.csv) | 741 | Career batting of every player. |
| [`career-bowling`](data/career-bowling.csv) | 576 | Career bowling of every player who bowled. |
| [`season-batting`](data/season-batting.csv) | 2,987 | Batting of every player in every season. |
| [`season-bowling`](data/season-bowling.csv) | 2,200 | Bowling of every player in every season. |
| [`fielding`](data/fielding.csv) | 3,297 | Catches, stumpings and run-outs by season (season 0 = career). |
| [`batting-by-phase`](data/batting-by-phase.csv) | 905 | Career batting in powerplay, middle and death overs, 30 balls or more in the phase. |
| [`bowling-by-phase`](data/bowling-by-phase.csv) | 1,013 | Career bowling in powerplay, middle and death overs, 30 balls or more in the phase. |
| [`batting-by-opponent`](data/batting-by-opponent.csv) | 4,565 | Career batting of every player against every franchise. |
| [`bowling-by-opponent`](data/bowling-by-opponent.csv) | 3,721 | Career bowling of every player against every franchise. |
| [`batting-by-position`](data/batting-by-position.csv) | 2,484 | Career batting of every player at each place in the order. |
| [`batting-by-venue`](data/batting-by-venue.csv) | 2,081 | Career batting of every player at each ground, three innings or more. |
| [`chasing-and-setting`](data/chasing-and-setting.csv) | 1,332 | Career batting split between first innings and chases. |
| [`dismissals`](data/dismissals.csv) | 2,757 | How every batter has been dismissed. |
| [`wicket-types`](data/wicket-types.csv) | 1,358 | The kinds of wicket of every bowler. |
| [`duels`](data/duels.csv) | 7,204 | Batter against bowler, every pair with 12 balls or more between them. |
| [`player-of-the-match`](data/player-of-the-match.csv) | 1,234 | Every player-of-the-match award. |
| [`hundreds`](data/hundreds.csv) | 125 | Every hundred. |
| [`four-wicket-hauls`](data/four-wicket-hauls.csv) | 257 | Every haul of four wickets or more. |
| [`fastest-fifties`](data/fastest-fifties.csv) | 2,115 | Every fifty with the balls it took to reach 50. |
| [`fastest-hundreds`](data/fastest-hundreds.csv) | 125 | Every hundred with the balls it took to reach 100. |
| [`partnerships`](data/partnerships.csv) | 2,404 | Every stand of 50 or more. |
| [`batting-pairs`](data/batting-pairs.csv) | 885 | Runs added together by every pair with five stands or more. |
| [`team-seasons`](data/team-seasons.csv) | 166 | Every franchise in every season: results, scoring rate with bat and ball. |
| [`head-to-head`](data/head-to-head.csv) | 83 | Every pair of franchises: matches, wins each, playoff meetings. |
| [`team-phases`](data/team-phases.csv) | 996 | Every franchise by season and phase, batting and bowling. |
| [`team-venues`](data/team-venues.csv) | 334 | Every franchise at every ground. |
| [`team-toss`](data/team-toss.csv) | 45 | Every franchise and the toss: what it chose and how it ended. |
| [`venues`](data/venues.csv) | 36 | Every ground: matches, average scores, share of chases won, highest total. |
| [`venue-seasons`](data/venue-seasons.csv) | 198 | Every ground season by season. |
| [`venue-phases`](data/venue-phases.csv) | 108 | Scoring rate and wickets by phase at every ground. |
| [`over-profile`](data/over-profile.csv) | 380 | What each of the 20 overs is worth, season by season. |
| [`phase-seasons`](data/phase-seasons.csv) | 57 | Scoring rate and wickets by phase in every season. |
| [`toss-seasons`](data/toss-seasons.csv) | 38 | The toss in every season: the choice and the result. |
| [`chase-by-target`](data/chase-by-target.csv) | 23 | Chases won by size of target, full matches only. |
| [`powerplay-wickets`](data/powerplay-wickets.csv) | 14 | Total and result by wickets lost in the powerplay. |
| [`dismissal-seasons`](data/dismissal-seasons.csv) | 134 | How wickets fell in every season. |
| [`extras`](data/extras.csv) | 166 | Wides, no-balls, byes and leg-byes by season and bowling side. |
| [`rare-nights`](data/rare-nights.csv) | 8 | How often the rarest feats have happened. |
| [`milestones`](data/milestones.csv) | 111 | Round numbers within reach next season at the recent pace of each player. |
| [`squads`](data/squads.csv) | 249 | Squads for the coming season, as far as announced. |
| [`similar-players`](data/similar-players.csv) | 1,705 | The five most similar records of every batter or bowler with 300 balls or more. |

## Reading the numbers

- A season is the year its first ball was bowled: 2007/08 is 2008. Super overs decide matches and never enter a career.
- A ball faced is every delivery except a wide; an over is six legal balls; byes and leg-byes are not charged to the bowler.
- **Runs above ordinary** compare each ball with what the league made of balls in the same season, over and wickets down. They carry over to the next season only in part.
- **Win chance added** is the story of a season, not a skill: it hardly repeats from one year to the next.
- With and without a player is a count, not proof of cause.
- There is no pre-match forecast: none of the ratings we tried beat a coin. The tests are on https://cricketnightly.com/track-record.
- A renamed franchise keeps its history under its latest name. Empty cell = not available.

## Licence and credit

The tables are computed by Cricket Nightly and published under CC BY 4.0. They contain information from a ball-by-ball archive made available under the Open Data Commons Attribution License (ODC-By) v1.0, https://opendatacommons.org/licenses/by/1-0/: the archive is credited on https://cricketnightly.com/data-license. Keep both credits when you pass the data on.

> Source: Cricket Nightly, https://cricketnightly.com (CC BY 4.0)

```bibtex
@dataset{ipl_cricket_analytics_open_data,
  title = {IPL Cricket Analytics Open Data}, author = {Cricket Nightly}, year = {2027},
  url = {https://cricketnightly.com/open-data}
}
```

Methods: https://cricketnightly.com/methodology. Independent project, not affiliated with the league, its board or any franchise; names are used only to identify them.
